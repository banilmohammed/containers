# mountpoint-s3

[Mountpoint for Amazon S3](https://github.com/awslabs/mountpoint-s3) (`mount-s3`), a FUSE-based filesystem for mounting S3 buckets, plus the AWS CLI.

- **Base:** `ubuntu:24.04`
- **mount-s3:** v1.25.0, installed from the official `.deb` release
- **AWS CLI:** v2, installed via the official installer

## Usage

### Non-HPC (Docker)

Docker needs explicit privilege/device flags for the FUSE mount to work:

```bash
docker pull ghcr.io/banilmohammed/mountpoint-s3:latest
docker run -it --rm \
  --cap-add SYS_ADMIN --device /dev/fuse \
  -v ~/.aws:/root/.aws:ro \
  ghcr.io/banilmohammed/mountpoint-s3:latest
```

Then, inside the container:

```bash
mkdir -p /mnt/my-bucket
mount-s3 my-bucket /mnt/my-bucket
```

Public buckets can be mounted without credentials using `--no-sign-request`:

```bash
mount-s3 --read-only --no-sign-request noaa-ghcn-pds /mnt/s3test
```

Unmount with `umount /mnt/my-bucket` (or `fusermount -u /mnt/my-bucket`).

### HPC (Hoffman2 / Apptainer)

```bash
apptainer pull mountpoint-s3.sif docker://ghcr.io/banilmohammed/mountpoint-s3:latest
apptainer exec --fusemount "container:mount-s3 my-bucket /mnt/my-bucket" mountpoint-s3.sif bash
```

Sample job script snippet:

```bash
#!/bin/bash
#SBATCH --time=01:00:00
#SBATCH --mem=4G

apptainer exec --fusemount "container:mount-s3 my-bucket /mnt/my-bucket" mountpoint-s3.sif \
  Rscript my_analysis.R
```

The mount only exists for the lifetime of that `apptainer exec` call, which is the lifetime of the job. If your workload needs the bucket mounted for 4 days, request `--time=4-00:00:00` on that same job — there's no way to set up the mount once and have it persist across separate later jobs; each job that needs the bucket mounts it itself, for however long it requests.

## Credentials

The image has no AWS credentials baked in — `mount-s3` and the AWS CLI read them the standard way, from `~/.aws/credentials` (and `~/.aws/config`) inside the container, or from `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_SESSION_TOKEN` environment variables.

**On Hoffman2 / Apptainer**, your credentials file lives at `~/.aws/credentials` in your regular Hoffman2 home directory:

```ini
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY
```

Apptainer bind-mounts your real `$HOME` into the container by default (unless you pass `--no-home` or `--containall`), so this file is already visible inside the container at the same path, `~/.aws/credentials` — no extra `--bind` flag needed for credentials specifically. If you ever run with `--containall`/`--no-home`, add it back explicitly:

```bash
apptainer exec --bind ~/.aws:/root/.aws:ro mountpoint-s3.sif mount-s3 my-bucket /mnt/my-bucket
```

**On Docker**, there's no automatic home-directory mount, so the credentials directory must always be bind-mounted explicitly, as shown in the Docker example above (`-v ~/.aws:/root/.aws:ro`).

For public buckets, skip credentials entirely with `--no-sign-request` (shown above).
