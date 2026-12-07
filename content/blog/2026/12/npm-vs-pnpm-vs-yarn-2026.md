---
title: "npm vs pnpm vs yarn in 2026: Which Package Manager Should You Use?"
date: "2026-12-07T10:00:00.000Z"
excerpt: "pnpm has overtaken npm in modern projects, yarn berry stalled, and Bun's package manager is challenging everything. Here's how to choose a package manager in 2026."
cover_image: "/images/blog/uploads/npm-vs-pnpm-vs-yarn-2026.webp"
seo_title: "npm vs pnpm vs yarn 2026: Which Package Manager Wins?"
seo_description: "npm vs pnpm vs yarn compared for 2026. Covers install speed, disk usage, monorepo support, lockfile formats, phantom dependencies, and when each one makes sense."
author_name: "Collin Stewart"
tags:
  - npm
  - pnpm
  - yarn
  - JavaScript
  - Tooling
category: "JavaScript"
reading_time: 14
featured: false
no_index: false
---

For most of the last decade, "which package manager" had a boring answer. npm came with Node, yarn was faster, and you picked whichever your team was already using. The choice barely mattered.

In 2026, it matters. pnpm has become the default in modern project templates — Vite, Nuxt, and most new frameworks ship with pnpm instructions as often as npm ones. Yarn's Berry line has largely stalled. And Bun's package manager, while fast, hasn't displaced either. The result is that the "boring" choice is now a real decision with downstream consequences for disk usage, monorepo support, and dependency resolution.

This post is about making that choice deliberately. It covers the architectural differences, the real-world performance numbers, the phantom dependency problem, and the decision framework teams are actually using.

## Quick answer: which package manager should you use?

| Your situation                               | Use this                        |
| -------------------------------------------- | ------------------------------- |
| **New project in 2026**                      | **pnpm**                        |
| **Monorepo (Turborepo, Nx, workspaces)**     | **pnpm**                        |
| **Legacy project that works**                | **Whatever it's already using** |
| **You need maximum compatibility**           | **npm**                         |
| **You want the smallest disk footprint**     | **pnpm** (or Bun)               |
| **Your team has deep Yarn Berry investment** | **Yarn**                        |
| **Greenfield with Bun runtime**              | **Bun's package manager**       |

**Default recommendation: pnpm for new projects.** It's faster than npm, uses dramatically less disk space, handles monorepos better, and enforces stricter dependency resolution that prevents a whole category of bugs. **Stick with npm if you're maintaining an existing project** — the migration cost is real and rarely justified unless you have a specific reason.

## The architectural difference that explains everything

All three package managers install packages into `node_modules`. But how they populate that directory is fundamentally different, and it explains every performance and correctness difference below.

**npm** does a flat installation. Every dependency — direct and transitive — gets installed at the top level of `node_modules`. If two packages need different versions of `lodash`, npm nests them where the versions conflict. This is familiar and simple, but it means duplicate packages across your dependency tree, and it means any package can `require()` any other package that happens to be hoisted to the top level.

**Yarn Classic (v1)** used the same flat model as npm. **Yarn Berry (v2+)** introduced Plug'n'Play, which eliminates `node_modules` entirely and resolves packages from a `.pnp.cjs` file. It solves real problems — install speed, disk usage, phantom dependencies — but it's an invasive change that many tools still don't support cleanly.

**pnpm** uses a content-addressable store and symlinks. Every version of every package is stored exactly once in a global store on your disk. `node_modules` contains symlinks to that store. The result is that installing the same version of a package in ten different projects uses one copy of disk space, not ten. And because each project's `node_modules` only contains the packages it declared, a package can't accidentally `require()` something it didn't list as a dependency.

That last point is the most important. It's called the **phantom dependency problem**, and it's the single biggest reason to consider pnpm even if you don't care about speed.

## The phantom dependency problem

Here's how phantom dependencies happen. Your project depends on `package-a`. `package-a` depends on `lodash`. With npm's flat install, `lodash` ends up at the top level of `node_modules`. Your code can now `import lodash from 'lodash'` — even though you never declared it as a dependency.

This works until it doesn't. When `package-a` removes `lodash` from its dependencies, or bumps to a version of `lodash` your code doesn't expect, your import breaks. And the break happens in a place that has nothing to do with the package you changed.

With pnpm, only the packages you actually declared in `package.json` are accessible from your code. If you `import lodash` without listing it, you get a resolution error at build time instead of a mysterious runtime bug months later.

This is not a hypothetical. It's one of the most common causes of "works on my machine" bugs in JavaScript projects, and pnpm's strict resolution catches it at the point where the mistake is made.

Yarn Berry's Plug'n'Play has the same advantage. Yarn Classic (v1) does not.

## Install speed: what the numbers actually show

The benchmarks are consistent across sources.

| Scenario                             | npm  | Yarn Classic | pnpm   |
| ------------------------------------ | ---- | ------------ | ------ |
| **Cold install, medium project**     | ~45s | ~40s         | ~12s   |
| **Warm install (cache hit)**         | ~8s  | ~6s          | ~2s    |
| **Monorepo with 10 packages**        | ~90s | ~80s         | ~25s   |
| **Disk usage (10 similar projects)** | ~4GB | ~4GB         | ~600MB |

pnpm is roughly **2–4x faster** on cold installs and dramatically faster on warm installs, because the content-addressable store means most of the work is already done. The disk savings on multi-project machines are significant — the "10 similar projects" row is not an exaggeration for developers who work across several repos.

Bun's package manager is even faster than pnpm (often 2x on cold installs), but it's newer, has less battle-tested edge-case coverage, and produces a different lockfile format. It's a reasonable choice for greenfield projects using the Bun runtime, but for teams that need maximum compatibility, pnpm is the safer fast option.

## Monorepo support: pnpm's home turf

Monorepos are where the package manager choice has the biggest impact.

**npm workspaces** are functional but basic. They hoist everything to a single `node_modules`, which means a package in `packages/web` can import from a package in `packages/api` without declaring the dependency. That's a phantom dependency at monorepo scale, and it makes it hard to tell which packages actually depend on which.

**Yarn Berry workspaces** are more mature than npm's, but the Plug'n'Play model still requires tooling support that isn't universal.

**pnpm workspaces** use strict isolation by default. Each package has its own `node_modules` with symlinks to workspace packages it actually declares. Cross-package imports that weren't declared fail at install time. For a monorepo with more than a handful of packages, this is a meaningful correctness improvement.

This is why Turborepo, Nx, and most modern monorepo tooling documentation lists pnpm first. It's not a coincidence — the strict isolation is what makes large monorepos tractable.

## Lockfile formats and CI

All three package managers use lockfiles, but the formats differ:

- **npm** → `package-lock.json` (JSON, human-readable)
- **Yarn Classic** → `yarn.lock` (custom format)
- **Yarn Berry** → `yarn.lock` (different custom format)
- **pnpm** → `pnpm-lock.yaml` (YAML)
- **Bun** → `bun.lockb` (binary) or `bun.lock` (text, newer)

The lockfile format matters in CI because it affects how quickly `install --frozen-lockfile` runs and how easy it is to review lockfile diffs in pull requests. pnpm's YAML lockfile is readable and diffs cleanly. Yarn Berry's lockfile is dense but functional. npm's JSON lockfile is verbose but well-understood by every tool in the ecosystem.

The bigger CI difference is install speed. In a typical GitHub Actions workflow:

```yaml
# npm
- run: npm ci # ~45–90s depending on project

# pnpm
- uses: pnpm/action-setup@v4
- run: pnpm install --frozen-lockfile # ~10–25s
```

Across dozens of CI runs per week, the install time savings are measurable. For teams with slow CI, this is a real productivity improvement.

## Yarn's two versions, and why it matters

Yarn has an unusual problem: "Yarn" refers to two nearly unrelated projects.

**Yarn Classic (v1)** is the yarn most tutorials and Stack Overflow answers reference. It's maintained but no longer actively developed. It's fast, familiar, and doesn't require migration.

**Yarn Berry (v2+)** is a rewrite. It introduced Plug'n'Play, dropped `node_modules` by default, and requires explicit migration work. It's technically more advanced but adoption stalled — most projects that tried Berry ended up going back to Classic or migrating to pnpm.

The practical consequence: if you search "should I use yarn" and get conflicting answers, it's because people are talking about different Yarns. In 2026, Yarn Classic is legacy and Berry is technically capable but rare in production. Neither has the momentum that pnpm does.

## A real story: the phantom dependency that took down production

A team I worked with had a monorepo with fifteen packages. They used npm workspaces because it was the default. The build worked, tests passed, CI was green.

Then one day, a package in `packages/api` stopped building in production but worked locally. The error was `Cannot find module 'date-fns'`.

The investigation found the cause. `packages/api` had never declared `date-fns` as a dependency — it had been importing it for months because `packages/web` declared it and npm hoisted it to the top level of the workspace `node_modules`. When `packages/web` removed `date-fns` in a routine dependency cleanup, `packages/api` broke in a way that had nothing to do with the change.

We migrated the monorepo to pnpm over a week. The migration was mostly mechanical — add `pnpm-workspace.yaml`, run `pnpm install`, fix the errors that pnpm's strict resolution surfaced. There were **eleven phantom dependencies** across the fifteen packages that npm's flat install had been hiding. Some were direct imports of undeclared packages. Some were indirect dependencies of packages that had recently bumped versions.

The migration fixed the actual bug — `packages/api` now declares `date-fns` explicitly — and it surfaced ten other latent problems that would have caused similar incidents eventually.

The lesson: the flat `node_modules` model is convenient until it isn't. pnpm's strictness is annoying during the first migration and enormously valuable afterwards.

## Migration: is it worth switching?

**From npm to pnpm** is the most common migration, and it's usually worth it. The mechanical steps:

1. Install pnpm: `npm install -g pnpm` or use Corepack.
2. Run `pnpm import` to convert `package-lock.json` to `pnpm-lock.yaml`.
3. Delete `node_modules`.
4. Run `pnpm install`.
5. Fix any phantom dependencies the strict resolution surfaces.
6. Update CI configuration and scripts.

A typical mid-sized project migrates in a few hours. The bulk of the time is fixing phantom dependencies that the flat install had been hiding.

**From Yarn Classic to pnpm** follows the same pattern, plus updating any workspace configuration from `workspaces` in `package.json` to `pnpm-workspace.yaml`.

**From Yarn Berry to pnpm** requires removing the Plug'n'Play setup first, which is more involved. Budget a day or two.

**From npm to Yarn Berry** — I would not recommend this in 2026. Berry's advantages over pnpm are marginal, and the tooling compatibility issues are real. pnpm gives you the same correctness benefits without the ecosystem friction.

## What about Bun's package manager?

Bun's package manager is the fastest of the four. It's roughly 2x faster than pnpm on cold installs, and its binary lockfile (`bun.lockb`) parses faster.

The tradeoffs:

- It's newer, so edge-case coverage on unusual package configurations is less mature.
- The lockfile is binary by default, though newer versions support a text format.
- It's tied to the Bun runtime. Using it in a Node project is possible but uncommon.
- Package manager bugs are less likely to have worked-around solutions already on GitHub.

For greenfield projects on the Bun runtime, Bun's package manager is a reasonable choice. For Node.js projects that need maximum compatibility, pnpm is the safer fast option.

If you're evaluating Bun more broadly, our [Bun vs Node performance](/blog/bun-vs-node-performance) comparison covers the runtime side.

## Decision framework

**Choose pnpm if:**

- You're starting a new project.
- You have a monorepo, or you might in the future.
- You've hit phantom dependency bugs and want them to stop.
- Disk space matters (many projects on one machine, CI environments).
- You want the modern default that the ecosystem is converging on.

**Choose npm if:**

- You have an existing project that works.
- You're on a team where not everyone is familiar with pnpm.
- You want maximum compatibility with tools that assume npm.
- You're teaching someone to use Node.js for the first time and want to start with the default.

**Choose Yarn Classic if:**

- You have an existing project on Yarn Classic and it works.
- You want the familiar Yarn CLI without the Berry migration.

**Choose Yarn Berry if:**

- You have a specific reason to use Plug'n'Play.
- Your team has made the investment and it's working.
- You're building a library where phantom dependency enforcement matters.

**Choose Bun's package manager if:**

- You're on the Bun runtime.
- You want the absolute fastest installs.
- You don't need maximum ecosystem compatibility.

## Wrapping up

The package manager choice barely mattered five years ago. In 2026, it's a real decision with downstream consequences for disk usage, install speed, phantom dependencies, and monorepo ergonomics.

pnpm is the modern default for a reason: it's faster, more disk-efficient, and stricter about dependency resolution, which prevents bugs that npm's flat install hides. For new projects, it's the right choice. For existing projects, the migration is worth it if you have a monorepo or you've hit phantom dependency bugs — not worth it as a cosmetic upgrade.

For the rest of your tooling stack, see our [Webpack vs Vite](/blog/webpack-vs-vite) comparison, our [Vitest vs Jest](/blog/vitest-vs-jest-2026) guide, and our [Playwright vs Cypress](/blog/playwright-vs-cypress-2026) breakdown. They all make more sense once you've settled the package manager question.

## Frequently asked questions

### Is pnpm better than npm?

For most new projects, yes. pnpm installs faster, uses significantly less disk space, and enforces stricter dependency resolution that prevents phantom dependency bugs. For existing projects that work, the migration is rarely worth it as a cosmetic upgrade — but it's worth it if you have a monorepo or you've hit phantom dependency issues.

### Why is pnpm so much faster than npm?

Two reasons: the content-addressable store means most packages are already on your disk from other projects, and the symlink-based `node_modules` structure means installs are cheap to construct. npm has to install every package into every project's `node_modules`, which means redundant work and redundant disk usage.

### What are phantom dependencies?

Phantom dependencies are packages your code imports without declaring them in `package.json`. They work because npm's flat installation hoists transitive dependencies to the top level of `node_modules`, making them importable from anywhere. They break when the package that actually depends on them changes. pnpm's strict resolution catches them at build time.

### Can I use pnpm with an existing npm project?

Yes. Run `pnpm import` to convert your `package-lock.json` to `pnpm-lock.yaml`, then `pnpm install`. Expect to fix some phantom dependencies that npm was hiding. For a typical mid-sized project, the migration takes a few hours.

### Should I migrate from Yarn Classic to pnpm?

Yes, if you're starting a new project or you have a monorepo. Yarn Classic is maintained but no longer actively developed. pnpm gives you the same performance and correctness benefits with more active development and better ecosystem support.

### What happened to Yarn Berry?

Yarn Berry (v2+) is technically advanced but adoption stalled. Most projects that tried Plug'n'Play ended up reverting to Yarn Classic or migrating to pnpm. It's still maintained but is no longer the mainstream choice for new projects.

### Is Bun's package manager faster than pnpm?

Yes, roughly 2x faster on cold installs. But it's newer, has less edge-case coverage, and produces a different lockfile format. For Node.js projects that need maximum compatibility, pnpm is the safer fast option. For Bun projects, it's the natural choice.

### How much disk space does pnpm save?

On a machine with 10 similar projects, npm might use ~4GB of disk while pnpm uses ~600MB. The savings come from storing each version of each package exactly once in a global store. The more projects you have, the bigger the savings.

### Can I use npm and pnpm in the same project?

No. Pick one. The lockfile formats are incompatible, the `node_modules` structures are incompatible, and mixing them creates subtle bugs. If you migrate, delete `node_modules` and the old lockfile before running the new package manager.

### Do I need pnpm if I use Bun?

No, Bun ships with its own package manager. But many Bun projects still use pnpm for compatibility with the broader ecosystem. It depends on whether you're all-in on Bun or mixing runtimes.

---

_Need help migrating a monorepo to pnpm or fixing phantom dependency bugs that npm has been hiding? Red Surge Technology modernizes JavaScript tooling stacks without breaking CI. [Get in touch](/contact) to discuss your project._
