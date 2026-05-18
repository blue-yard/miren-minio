# miren-minio

A working recipe for running [MinIO][minio] as an S3-compatible object storage server on [Miren][miren], with a persistent disk that actually persists.

[minio]: https://min.io/
[miren]: https://miren.md/

## Why

If your Miren app needs to store files — uploaded attachments, generated reports, anything bigger than a database row — you need somewhere to put them. AWS S3 works fine but adds an external dependency and egress costs. This recipe stands up your own S3-compatible bucket on a Miren-managed disk.

## What you get

- A MinIO instance routed at the public hostname of your choice
- A 10 GB persistent disk that survives sandbox replacement and redeploys
- The admin console (port 9001) bound to loopback inside the container — not internet-accessible — so you can only reach it via `miren app run` or an SSH tunnel
- Standard S3 API on port 9000

## Files

```
.miren/app.toml      Miren manifest: service, disk attachment, root-cred env vars
Dockerfile.miren     Pinned MinIO image, ENTRYPOINT with loopback-only console
README.md            This file
LICENSE              MIT
```

## Deploy

### 1. Clone and rename

```sh
gh repo clone blue-yard/miren-minio my-minio
cd my-minio
```

Open `.miren/app.toml` and pick a name (the default is `minio`; you probably want something more specific like `acme-storage` if multiple apps in your cluster might want object storage).

### 2. Generate root credentials and capture them somewhere safe

These are MinIO's superuser credentials. You'll use them only to bootstrap the initial bucket and a scoped service account — applications should never see them.

```sh
MINIO_ROOT_USER="minio-admin"
MINIO_ROOT_PASSWORD="$(node -e 'console.log(require("crypto").randomBytes(32).toString("base64url"))')"
# (Or `openssl rand -base64 32 | tr -d '/+='` if Node isn't on your machine.)
```

Store both somewhere durable (1Password, Bitwarden, a password manager — anywhere except your shell history). You'll need them again whenever you want to manage users, policies, or service accounts.

### 3. Deploy

```sh
miren deploy -f \
  -s "MINIO_ROOT_USER=$MINIO_ROOT_USER" \
  -s "MINIO_ROOT_PASSWORD=$MINIO_ROOT_PASSWORD"
```

The `-s` flag marks the env vars as sensitive (masked in `miren env list`). Both vars are required — MinIO refuses to start without them.

### 4. Set a route

```sh
miren route set <hostname> <app-name>
miren route set-default <app-name>
```

`<hostname>` is whatever subdomain you want to serve MinIO on (e.g. `storage.example.com`). DNS for that hostname must already point at your Miren cluster's edge IP, and the cluster's TLS cert must cover it. If your cluster uses Let's Encrypt with a wildcard cert for your apex, this is automatic; if your cluster does per-app SNI provisioning, follow your operator's process there.

### 5. Verify the service is up

```sh
curl https://<hostname>/minio/health/live
# Expect: HTTP/1.1 200 OK
```

If you get something else, see [Troubleshooting](#troubleshooting) below.

### 6. Bootstrap a bucket and a scoped service account

Use the [MinIO client (`mc`)][mc] to point at your new instance using the root credentials from step 2.

[mc]: https://min.io/docs/minio/linux/reference/minio-mc.html

```sh
mc alias set myinstance https://<hostname> "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"
mc admin info myinstance     # smoke test
```

Create the bucket:

```sh
mc mb myinstance/my-bucket
```

Create a scoped service account (the credentials your application will actually use). The policy below grants read/write/delete only on `my-bucket` — the service account cannot create, delete, or enumerate other buckets.

```sh
cat > /tmp/bucket-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
EOF

mc admin user svcacct add myinstance "$MINIO_ROOT_USER" \
  --policy /tmp/bucket-policy.json
```

The output prints an `Access Key` and `Secret Key`. **Capture these now** — there is no way to retrieve the secret key later, only to rotate it.

### 7. Wire the bucket into your application

Most S3-compatible SDKs (including AWS SDK v3 for Node, boto3 for Python, etc.) need four pieces of configuration:

```
STORAGE_BUCKET     = my-bucket
STORAGE_ENDPOINT   = https://<hostname>
STORAGE_ACCESS_KEY = <from step 6 — the scoped service account, NOT the root user>
STORAGE_SECRET_KEY = <from step 6>
```

Set these on whichever Miren app(s) consume the bucket:

```sh
miren env set -a my-app \
  -e "STORAGE_BUCKET=my-bucket" \
  -e "STORAGE_ENDPOINT=https://<hostname>" \
  -s "STORAGE_ACCESS_KEY=<svcacct access key>" \
  -s "STORAGE_SECRET_KEY=<svcacct secret>"
```

For the AWS SDK specifically, configure your S3 client with `endpoint`, `region: 'auto'`, and `forcePathStyle: true`. MinIO supports both path-style and virtual-hosted-style addressing, but path-style works without DNS shenanigans.

### 8. Confirm persistence (recommended)

Worth doing once, so you know the disk really does what it says.

```sh
# Write a marker
echo "persistence-marker-$(date +%s)" > /tmp/marker.txt
mc cp /tmp/marker.txt myinstance/my-bucket/_persist/marker.txt

# Force a sandbox replacement
miren sandbox list | grep <app-name>     # note the sandbox ID
miren sandbox stop <sandbox-id>
# Wait ~30 seconds for the fixed pool to spin up a replacement
miren sandbox list | grep <app-name>     # confirm a different sandbox is now running

# Read the marker back
mc cat myinstance/my-bucket/_persist/marker.txt
# Should print the same value you wrote.
```

If the marker survives, the persistent disk is working as advertised.

## Gotchas

### The ephemeral → persistent transition wipes state

If you deploy this app **without** the disk block first (because you wanted to test routing, or you copy-pasted from a template that didn't include it), and **then** add the disk block in a later deploy: the first disk-block deploy will mount an empty persistent volume over what was previously ephemeral container storage. MinIO will see `/data` as a fresh install and re-initialize — your buckets and service accounts will be gone.

The state was never on the persistent disk; previous deploys wrote to the container's overlay filesystem. Re-run the bootstrap (step 6 above) and rotate any captured credentials that pointed at the lost state.

If you deploy the disk block from day one, you never hit this. The recipe in this repo is correct from day one.

### Verify disks via `miren debug disk list` — and don't truncate the output

After the first deploy:

```sh
miren debug disk list | grep -B 1 -A 5 'Created By: app/<your-app>'
```

Don't `head -10` the raw output — the disk list grows over time and yours may not be at the top. Filter by the `Created By:` attribution instead.

### Persistent disks require `mode = "fixed"` and `num_instances = 1`

A persistent disk leases to a single sandbox at a time. You cannot autoscale a service that holds a disk. This recipe declares the concurrency block correctly; if you adapt it, don't drop those lines.

### The admin console is loopback-only by design

The Dockerfile passes `--console-address 127.0.0.1:9001` so port 9001 only listens on the container's loopback interface. The Miren router only exposes ports listed in the Dockerfile's `EXPOSE` directive (only 9000 here), so even if 9001 were on a routable interface, it wouldn't be reachable externally. To use the admin UI:

```sh
miren app run -a <app-name>
# Inside the sandbox:
curl http://127.0.0.1:9001
# Or set up an SSH-style port-forward from your laptop through the sandbox.
```

The web console is convenient for browsing buckets and managing users, but everything it does is also doable from `mc`.

## Sizing

The default disk is 10 GB. To start larger, edit `size_gb` in `.miren/app.toml` **before the first deploy** — `size_gb` is only used at disk creation; subsequent deploys reuse the existing disk regardless of what the file says.

To grow an existing disk after the fact, check your Miren cluster's disk-resize tooling (`miren disk --help` and related). The mechanism varies by cluster setup.

## Limitations and what this recipe doesn't do

- **Single-node only.** No erasure coding, no high availability. If the underlying disk fails, your data goes with it. For production durability, run multi-node MinIO (and that's a different recipe — Miren's persistent-disk leasing is single-sandbox-only).
- **No backup or snapshot policy.** Set up your own (`mc mirror` to another bucket, periodic `mc admin cluster bucket export`, or your cluster's disk-snapshot tool).
- **No object lifecycle policies configured.** Add via `mc ilm rule add` after deploy if you need TTL on objects.
- **No CDN, no caching layer.** Bytes go through Miren's edge nginx on every request. Fine for backend service-to-service traffic; revisit if you're serving lots of public reads.

## License

MIT. See [LICENSE](LICENSE).

## Background

Built during the 2026-05-18 provisioning of an attachment store at [Blue Yard][by]. The internal deployment of this recipe is `blue-yard/byip-storage` (private). This repo is the generic, reusable bits.

[by]: https://blueyard.com/
