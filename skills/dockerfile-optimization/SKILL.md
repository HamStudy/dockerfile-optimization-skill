---
name: dockerfile-optimization
description: Writes, reviews and speeds up multi-stage Dockerfiles and docker buildx / BuildKit pipelines, with a focus on cache reuse, including external cache (registry or S3) for ephemeral or multi-node builders. Use whenever creating or editing a Dockerfile, .dockerignore, bake file or CI image build, when image builds are slow or the cache keeps missing, and when setting up --cache-to/--cache-from, cache mounts, buildkitd pools or multi-platform builds, even if the request only says "containerize this".
---

# Dockerfile optimization

Aim for the lowest expected build time on the builders that will really run it: for each kind of change, how often it happens × the work it triggers, plus the time spent moving cache. When two rules of thumb conflict, that sum decides.

1. **Find out whether the builders are warm or cold.** A cold one (ephemeral CI, any node of a pool) starts with only what a remote cache supplies. If unsure, design for cold: that also works warm, but not the reverse. **If they are cold, or the task involves S3, a registry cache or any `--cache-to` or `--cache-from`, read [references/remote-cache.md](references/remote-cache.md) now.** Its modes, refs, expiry, permissions and credentials aren't covered here, and mistakes with them are mostly silent: the build stays green and runs cold.
2. **Rank the changes** by how often they happen, from Git history if there is any. Usually source ≫ package manifests (versions, scripts) > lockfile > base image or toolchain. Some builds needn't happen: reuse an image that a trusted build made from the same tree (tag images with `git rev-parse HEAD^{tree}`), skip targets a commit can't affect, promote by digest instead of rebuilding per environment, and batch dependency and base updates.
3. **Time a build for each kind of change** ([Measure](#measure)), before restructuring and again after. Start with the steps that are both slow and often rerun.
4. **Decide which steps each change should rerun**, then shape the stages until only those do.

## How BuildKit decides

- **Stages are a graph.** Only stages the target reaches will run. Independent ones run in parallel, so the longest chain sets the build time.
- **A `RUN` is keyed on its text, environment, mounts and everything before it**, not on the files it reads. One miss reruns the rest of the chain, including stages that continue it with `FROM`.
- **`COPY`, `COPY --from` and bind mounts are keyed on the content they bring in**: path, bytes and permission bits, not mtime. So `COPY --from` is where a cascade can stop: if a stage reruns but the files copied out of it are identical (no timestamps or commit IDs in them), everything downstream still hits, even through a remote cache.
- **Every `ENV`, and every `ARG` with a value, is part of each later `RUN` in its stage**, referenced or not. The contents of cache mounts and secrets are not.
- **A hit is not free on a cold node.** The first step that must run needs the whole filesystem beneath it downloaded and unpacked, which is often the longest part of the build. Layers nothing needs are never pulled.

## Where saved work can live

| | On a cold node | When its input changes |
|---|---|---|
| **Image layer** | restored from the remote cache | the whole step is redone |
| **Cache mount** (`RUN --mount=type=cache`) | empty: mounts are never exported | only the difference is redone |
| **The tool's own remote cache** (sccache, Turborepo, Gradle, `GOCACHEPROG`), or a nearby package mirror | available | only the difference is redone |
| **An image you publish**, for slow or huge content that rarely changes (toolchains, browsers, CUDA, models) | pulled like any base | nothing, until you rebuild and adopt it |

Use layers for what most commits leave alone, and a mount or the tool's own cache for the step they rerun.

- **Don't leave a step's only result in a cache mount** (`go mod download` is the classic case). On a cold node that step comes back `CACHED` with an empty mount, and the next step silently redoes its work. Put the result in a layer.
- **For a compiler cache, also seed a mount from that layer:** `--mount=type=cache,target=X,from=deps,source=X`. Compiling modifies the cache (Go's even on a hit), so without the mount every commit stores another copy.
- **Mounts are disposable, and shared by every build on the node.** Set an `id` naming the project (and the platform, for compiled output), because the default is only the target path. Tools that judge freshness by mtime (Cargo's `target`, make) can ship stale binaries from one, so give them the layer as a writable bind mount (`--mount=from=deps,…,rw`), whose writes are discarded.

## Shaping the stages

- **Give each expensive step the narrowest input it truly depends on.** For an install, copying the manifest and lockfile first isn't enough: a version bump or an edited script still reruns it, and npm (in two places), uv and Cargo lockfiles repeat the version. Install from the lockfile alone if the tool can (`pnpm fetch`). `COPY --parents */*/package.json ./` (Dockerfile 1.20+) collects a monorepo's manifests.
- **Otherwise manufacture the narrow input.** A cheap stage reduces the broad input to a small, deterministic file or tree, and the expensive stage takes only that, with `COPY --from` (`FROM` would rerun it regardless). `cargo chef`, `uv export` and pruned workspaces do this. For npm, write both files without `version`, tool settings, scripts other than install hooks and, for a production-only install, the dev entries. Bring in the real `package.json` just before the first step that needs it. Remove fields rather than pick the dependency lists: `overrides` and `workspaces` matter too.
- **Split steps whose parts change at different rates**, and keep the slow, stable part (a browser, PyTorch) upstream of anything that source changes touch.
- **Compile dependencies in the dependency stage, not just download them** (Go, Rust, C++), or every cold build recompiles them. The real build reuses the result only if its flags are identical, so set them once, in `ENV`.
- **Keep per-build values away from expensive steps.** Attach a commit SHA, date or version with `--label` or `--annotation`, set it in `ENV` after the last `RUN`, or declare its `ARG` directly above the one cheap step that needs it. buildx also forwards `SOURCE_DATE_EPOCH` from CI's environment by itself: a per-commit value reruns every `WORKDIR` and all that follows.
- **Fan out, then join cheaply.** Put unrelated work in sibling stages. That includes checks, which then run only if CI builds their target too (one `bake` call can build it beside the image). `FROM deps` copies nothing, but reruns whenever `deps` does. `COPY --from=deps` reruns only when the files change, but stores and uploads them again. A bind mount (`RUN --mount=from=deps,…`) avoids both, if only that step needs the files.
- **Keep every stage small.** Cold nodes download builder stages too, so use slim bases, share one between stages, and delete leftovers in the `RUN` that made them. The runtime stage gets only what runs, with production dependencies from an install of their own (pruning after the build would rerun on every commit).
- **End the runtime stage with `COPY --link` lines, most volatile last, followed only by metadata** (`ENV`, `USER`, `CMD`), not `RUN` or `WORKDIR`. A cold node can then push without downloading the layers beneath, and the copies survive a base image change. `--link` needs a numeric `--chown`, is silently turned off by `--chmod`, and overwrites the directories leading to its target: copying into `/bin` on Debian removes the shell, and copying into `/tmp` or an app-owned `/app` can leave it writable only by root.
- **Pin base images by digest** and let a bot bump them. A moving tag rebuilds everything at a moment you didn't choose, and lets nodes disagree about keys. Omit `# syntax` unless you need a newer frontend than the daemon's own: every cold node has to fetch it.
- **Multi-platform:** cross-compile (`FROM --platform=$BUILDPLATFORM`) rather than emulate, and declare `ARG TARGETARCH` late, so that the steps before it run once for all platforms.
- **Pass secrets only with `--mount=type=secret`.** A `mode=max` cache exposes every builder layer, including files a later step deletes.
- **Keep the context small and stable.** It is uploaded on every CI build, and a broad `COPY` is keyed on every file it can see. Write `.dockerignore` as an allowlist where practical, but Git contexts (the default in `docker/build-push-action`) ignore it: pass `context: .` or narrow every `COPY`. Permission bits count too: checkouts under different umasks (GitLab's Docker executor) miss each other's cache, so normalize modes before building (`COPY --chmod` comes too late).

## Measure

Simulate a cold node:

```bash
docker buildx create --name cold --driver docker-container
docker buildx build --builder cold --cache-to type=local,dest=/tmp/cache,mode=max .
docker buildx prune --builder cold -af    # it now remembers nothing, cache mounts included
# make one change, then:
docker buildx build --builder cold --cache-from type=local,src=/tmp/cache --progress=plain .
docker buildx rm cold                      # when finished
```

Prune and repeat for each change you ranked, plus no change and a new commit SHA. Then do it once with the pipeline's real cache flags and a scratch ref, for real transfer times and for import and export errors, which show up only in the log.

In each log, follow the longest chain and act on where its time went. A fix saves at most the gap to the next longest chain.

- **A step that needn't have run.** The first one that isn't `CACHED` is the cause; the rest is consequence. If it misses only when cold, look at the export (mode, ref, platform, BuildKit version). If it misses warm too, look at its inputs (an `ARG`, `SOURCE_DATE_EPOCH`, permission bits, a broad `COPY`).
- **A step that had to run.** Find out what it spends its time on (`cargo build --timings`, `gradle --profile`), then split off what didn't change, make it incremental, or give it more CPU.
- **Downloading**, logged as `sha256:…` and `extracting` lines under a step marked `CACHED`. Shrink what lies beneath the first step that runs, or stop caching a layer that is quicker to rebuild.
- **Exporting**, which the command waits for even when nothing changed. Export fewer layers, less often, or after the deploy has started.

Stop when what remains is work the change requires, and leave out any stage that doesn't earn its place in the timings.

If you can't run Docker, take step times from a recent CI log and trace each change through the file by hand.
