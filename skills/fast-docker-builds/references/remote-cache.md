# Remote cache and builder pools

A remote cache carries cache keys and layers. It does not carry cache mounts, the uploaded build context, or work in progress on another node. A pool therefore wants two things: related builds sent to the same node for speed, and a remote cache for when a build lands elsewhere.

## Flags

```
--cache-from type=registry,ref=$REPO:cache-api-$BRANCH
--cache-from type=registry,ref=$REPO:cache-api-main
--cache-to   type=registry,ref=$REPO:cache-api-$BRANCH,mode=max,compression=zstd,ignore-error=true
```

For S3, use `type=s3` and replace `ref` with `region`, `bucket`, `name` and optionally `prefix` (with its trailing slash). Blobs are shared between names, so many names cost little.

- **`mode=max`** stores every stage; the default, `min`, only the final image's layers. A misspelled mode silently means `min`.
- **A builder layer is worth exporting only if the run time it saves, times the odds of reuse, beats compressing, uploading, downloading and unpacking it.** Compiled output usually passes; a big tree that is merely unpacked (`node_modules`, OS packages) may not. To export only what passes, build that stage separately (`--target deps`) with its own ref. The final image's layers always pass: a rebuilt one gets a new digest, so every host pulls it again.
- **`ignore-error=true`** matters because a failed cache export otherwise cancels the image push too.
- **`compression=zstd`** (on S3, from BuildKit v0.34) compresses several times faster than gzip. Set it on the image output too (`--output type=image,push=true,compression=zstd`), or the cache reuses the image's gzip layers. Docker before 23 can't pull zstd. Avoid `force-compression`, which downloads and recompresses everything.

## Backend

- **Registry** is the default choice: access control already exists, and layers shared with the image are stored once if the cache lives in the same repository under another tag. Its limit is that a cache config over 1 MiB exports fine but can't be imported.
- **S3** has no such limit and can use the daemons' own IAM role, but nothing protects objects that are still needed (see [Expiry](#expiry)).
- Either way, keep it in the builders' region. Pulling layers is the main cost of a partial hit.

## Refs

- **Every export replaces its ref.** So each thing that is built separately needs its own (image or target, platform, branch), or builds evict each other. Write yours; read yours and main's, in test builds too. In bake, set `cache-to` per target.
- Import two or three refs at most. Every step's lookup waits for all of them, so one that hangs stalls even a fully warm build. Keep a switch that drops the cache flags.
- Turn branch names into valid tags, give cache tags a prefix no image tag uses, and allow overwriting them: with ECR's immutable tags, exempt that prefix (`IMMUTABLE_WITH_EXCLUSION`), or every export after the first fails.
- **Rebuild refs from nothing on a schedule**, with `--no-cache` and no `--cache-from`. When a stage reruns with identical output, re-exporting keeps the old records too, so the ref grows with every build: exports slow down, and a registry ref can reach the 1 MiB limit. The rebuilt layers get new digests, so hosts pull them again; keep huge ones in a base image you publish.

## When to export

Exporting costs time even when nothing changed, so export where someone will read it: always from main, and from a pull request only if its later builds will gain more than the export costs.

The push doesn't wait for the export, but the command does. If that holds up a deploy, push without `--cache-to` first, then repeat the build on the same node to export.

A failed build exports nothing. If tests often fail, export from a build that stops just before them.

## Expiry

**Manifests must expire before the blobs they point to.** If a blob is gone but its manifest is alive, the build fails (`not found`, `NoSuchKey`), and `ignore-error` doesn't help. If the manifest is gone, the build just runs cold. To recover, delete the manifest or drop the `--cache-from`.

- S3: use separate lifecycle rules, for example `<prefix>manifests/` after 7 days and `<prefix>blobs/` after 14. Only exports renew a blob, and only once it is a day old (`touch_refresh`), so leave several days between the two.
- Registry: expire only the cache tags, and leave blobs to the registry's own garbage collection. Clean up untagged manifests only in a repository that holds nothing but cache, because images deployed by digest and the platforms of a multi-platform image can be untagged too.

## S3 access

- **buildx sends the client's AWS credentials to the daemon, where they override the daemon's own role.** If the client's belong to another account, imports fail quietly and, with `ignore-error`, so do exports. To use the daemon's role, give buildx no credentials, or pass `access_key_id=,secret_access_key=` (empty) on both flags. The daemon's role also suits long builds, because forwarded credentials are captured at the start and can expire before the export.
- **Writers need** `s3:GetObject`, `s3:PutObject` and `s3:AbortMultipartUpload` on the prefix, plus `s3:ListBucket` on the bucket. Without `ListBucket`, S3 answers 403 instead of 404 for a missing blob and the export fails. Readers need `GetObject` and `ListBucket`. Nothing needs delete.
- S3-compatible stores need `endpoint_url` and usually `use_path_style=true`.

## Several platforms

- **One node builds them all** (cross-compiling): one ref holds every platform.
- **Each platform has its own native node:** all nodes write the same ref and the last one wins. Run one build per platform with its own ref, push by digest (`--output type=image,name=$IMAGE,push-by-digest=true,name-canonical=true,push=true`, digest from `--metadata-file`), then join them with `docker buildx imagetools create -t $IMAGE:$TAG $IMAGE@$DIGEST…`.

## Running a pool

- **Route by what shares work**: usually the repository, or repository plus image once one node can't keep up. Hash that to a node, with a fixed second choice for when it is full, and connect with the `remote` driver. buildx doesn't do this for you: among nodes of the same platform it always picks the first, and the `kubernetes` driver's `sticky` mode hashes the client's checkout path, which in CI is often the same for every repository.
- **Build related targets in one `bake` call** on one node, so that shared stages run once. Each image is pushed as soon as its own target finishes; `--jobs=defer-output` (buildx 0.38+) holds every push until all targets, tests included, have built.
- **Keep nodes identical.** The BuildKit version, the Dockerfile frontend (so pin any `# syntax`) and flags such as `--network`, `--ulimit` and `--shm-size` all feed cache keys. Upgrade all nodes together and expect one cold round.
- **Set garbage collection explicitly.** By default, cache mounts idle for 48 hours are dropped, so a weekend can empty them, and total cache is capped at 100 GB, or less on a small disk. Any `gcpolicy` you write replaces all the defaults.
- **Give each daemon its own persistent volume** (a StatefulSet, not a Deployment), so that a restart doesn't leave it cold, and enough throughput to unpack layers for several builds at once (a default gp3 volume has 125 MiB/s). The state directory is locked, so it can't be shared, and network filesystems break it.
- **Let running builds finish on shutdown:** set `terminationGracePeriodSeconds` above your longest build, or every rollout and scale-down kills some.
- **Put a registry mirror next to the pool** for base images, and raise `maxRegistryConcurrency` (under `[system]` in `buildkitd.toml`) on busy nodes (the default is 4 connections per registry for the whole daemon).
- **Push from the builder.** `--load` sends the whole image back to the client.
- **Check what each daemon really runs** with `docker buildx inspect`: its GC policy (the `kubernetes` driver has dropped its config in some setups) and its snapshotter (`native`, a fallback on some rootless setups, copies the whole filesystem for every step).
- **Track build time per image**, because a build that went cold still looks green. Alert on `ERROR importing cache manifest` too (harmless on a branch's first build), but S3 logs nothing when a manifest is missing or its name is mistyped.

## Trust

Restrict reading a cache as you would the source. Anyone who can write a ref can alter the builds that import it, so untrusted builds may read main's cache but must write elsewhere or not at all. Builds that share a daemon also share its local cache, whatever the remote policy says.

Checked against BuildKit v0.35 and buildx v0.39 (December 2026). Defaults and limits change, so confirm any that a design depends on.
