# dockerfile-optimization skill

A skill that teaches coding agents to write multi-stage Dockerfiles that build
quickly, and to keep them quick when the builder starts with no local cache.

## Why

How fast an image builds depends on how often each kind of change happens, how
much work it triggers, and how long it takes to move cache to the machine doing
the build. This skill teaches that reasoning instead of a list of rules, so that
an agent can adapt when a project doesn't fit the usual patterns:

1. **Measure, then restructure.** Time a build for each kind of change, and start
   with the steps that are both slow and often rerun.
2. **Rerun only what a change requires.** Give each expensive step the narrowest
   input it depends on. A version bump in `package.json`, for example, shouldn't
   reinstall every dependency.
3. **Know where saved work lives.** Layers, cache mounts, a tool's own cache and
   published base images behave differently when a builder starts empty.
4. **Design for cold builders.** Ephemeral CI and multi-node BuildKit pools need
   their cache exported to a registry or S3. Most mistakes there are silent: the
   build stays green and runs cold.

## What's in it

```text
skills/dockerfile-optimization/
├── SKILL.md              # how BuildKit decides, shaping stages, measuring
└── references/
    └── remote-cache.md   # registry and S3 cache, several platforms, builder pools
```

Agents read the reference only when builders are cold or a remote cache is
involved. Both files were checked against BuildKit v0.35 and buildx v0.39
(December 2026).

## Install

```bash
npx skills add HamStudy/dockerfile-optimization-skill
```

Or copy `skills/dockerfile-optimization/` into a skill directory that your
coding agent supports.
