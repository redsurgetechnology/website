---
title: "Cloudflare CLI (cf) 1.0: What It Is and How to Migrate from Wrangler"
date: "2026-12-11T10:00:00.000Z"
excerpt: "Cloudflare CLI 1.0 shipped December 8 with 2,900+ commands, typed TypeScript config, and JSON-by-default output. Here's what changed from Wrangler and how to migrate."
cover_image: "/images/blog/uploads/cloudflare-cli-cf-1-0-migration-guide.webp"
seo_title: "Cloudflare CLI (cf) 1.0: Wrangler Migration Guide 2026"
seo_description: "Cloudflare CLI (cf) 1.0 replaces Wrangler as the default CLI. Learn the 2,900+ commands, cloudflare.config.ts, Build Output v1, agent support, and the one-command migration."
author_name: "Collin Stewart"
tags:
  - Cloudflare
  - CLI
  - DevOps
  - Web Development
  - Tooling
category: "Web Development"
reading_time: 15
featured: false
no_index: false
---

On December 8, 2026, Cloudflare shipped **Cloudflare CLI (`cf`) 1.0** as generally available — and declared it the recommended default CLI for all Cloudflare projects, new and existing.

That's a bigger deal than it sounds. The previous CLI, Wrangler, had been the entry point to Cloudflare's developer platform since Workers launched. Every tutorial, every `wrangler.jsonc` file, every CI pipeline written in the last several years assumes Wrangler. The new CLI doesn't extend Wrangler — it replaces it, with a different command surface (2,900+ commands vs Wrangler's ~280), a different configuration format (`cloudflare.config.ts` vs `wrangler.jsonc`), and a different output contract (JSON to stdout, everything else to stderr).

The reason isn't developer ergonomics. It's that **48% of Wrangler usage is now AI agents**, and Wrangler wasn't built for them.

This guide covers what `cf` actually is, why Cloudflare made the switch, what the migration looks like, and where the rough edges are. If you've been putting off the upgrade because "Wrangler works fine," this is the post that explains why it's worth doing now rather than later.

## Quick answer: what changed?

| What                  | Wrangler                                  | `cf` 1.0                                  |
| --------------------- | ----------------------------------------- | ----------------------------------------- |
| **Command count**     | ~280 hand-built                           | 2,900+ generated from API schemas         |
| **Configuration**     | `wrangler.jsonc` / `wrangler.toml`        | `cloudflare.config.ts` (TypeScript)       |
| **Default output**    | Unicode tables, `--json` on some commands | JSON to stdout, everything else to stderr |
| **Command discovery** | Read docs                                 | `cf cli search "plain language task"`     |
| **Dry run**           | Per-command                               | `--dry-run` on every API command          |
| **Bundler**           | esbuild                                   | Vite 8 + Rolldown (esbuild fallback)      |
| **Build artifacts**   | Rebuild per environment                   | Build once, deploy with `--prebuilt`      |
| **Migration**         | —                                         | `cf migrate` (one command)                |
| **Node requirement**  | 18+                                       | **22.18+** (Bun not supported)            |

**The one-sentence version:** `cf` is a CLI generated from Cloudflare's OpenAPI schemas rather than written by hand, which is why it covers every API operation and why the output is machine-readable by default.

## Why Cloudflare actually replaced Wrangler

The public framing is agent usage, and the numbers back it up.

In 2025, agents were a single-digit percentage of Wrangler usage. By March 2026, they were **25%**. By the end of September 2026, **48%**. And agents behave differently from humans: they use nearly twice as many distinct commands per day, and they're almost four times more likely to use six or more commands in a session[reference:0].

That usage pattern collided with Wrangler's architecture. Wrangler was built by individual product teams, each contributing commands with their own naming conventions. `d1 info`, `hyperdrive get`, and `workflows describe` all mean roughly the same thing — "show me details about this resource" — but each team named it differently[reference:1]. For a human reading documentation, that's a minor annoyance. For an agent trying to discover the right command without loading 3,000 operations into its context window, it's a real barrier.

Cloudflare's fix was structural: build a new pipeline (**Forge**) that generates CLI commands directly from the same OpenAPI schemas that power the API docs. Instead of 280 hand-written commands, you get 2,900+ generated ones, all following the same conventions, all supporting `--dry-run`, all emitting JSON by default[reference:2].

The result is a CLI that a human can use and an agent can _navigate_. That distinction matters more than it sounds.

## The config file is now TypeScript

The biggest change in your repository isn't the command names. It's `cloudflare.config.ts`.

```typescript
// cloudflare.config.ts
import { bindings, defineConfig, triggers } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig(({ mode, isPreview }) => {
  const isStaging = mode === "staging";

  return {
    worker: {
      name: isStaging ? "api-staging" : "api",
      entrypoint,
      compatibilityDate: "2026-12-08",
      env: {
        DB: bindings.d1({ id: isStaging ? "<STAGING_DB_ID>" : "<PROD_DB_ID>" }),
        LOG_LEVEL: bindings.text(isPreview ? "debug" : "info"),
        CACHE: bindings.kv({ id: isStaging ? "<STAGING_KV>" : "<PROD_KV>" }),
      },
      triggers: [
        triggers.fetch({ pattern: "api.example.com/*" }),
        triggers.scheduled({ schedule: "0 * * * *" }),
      ],
    },
  };
});
```

Three things are happening here that weren't possible with `wrangler.jsonc`.

**It type-checks.** The `bindings` helpers are typed. If you pass a KV namespace ID where a D1 database ID belongs, your editor catches it. So does your coding agent, if it's using a language server[reference:3].

**It infers Worker types.** The `with { type: "cf-worker" }` import connects the config directly to your Worker's `env` types. You get autocomplete for `env.DB` inside your Worker code without a separate `wrangler types` step[reference:4].

**It's real code.** Imports, helper functions, environment variables, async values — all available. Instead of duplicating `env` blocks for staging and production, you branch on `mode` inside one function. Cloudflare reports condensing some internal Wrangler configs by **40%**, from over 5,000 lines to a fraction of that[reference:5].

That last point is the one that changes how teams work. Duplicated `env` blocks were a persistent source of drift — production and staging configs that slowly diverged until something broke. A single function that branches on mode eliminates the drift by construction.

## JSON by default, everything else on stderr

This is the design decision that most clearly signals who the CLI is built for.

In Wrangler, agents had to append `--json` to every command and then filter the result with `jq`. But only _some_ commands supported `--json` — many returned Unicode tables designed for human terminal output, which agents had to parse anyway[reference:6].

`cf` inverts that. Every API command writes structured JSON to stdout. Prompts, progress indicators, and pagination metadata go to stderr. The two streams are separate, so piping to `jq` works cleanly and agents get machine-readable output without an extra flag[reference:7].

```bash
# Pipe structured JSON directly to jq
cf zones list | jq -r '.[].name'

# Preview a request before sending it
cf dns records create --dry-run
```

That `--dry-run` flag is on every API command, not just some. It validates required body input, reads piped secret values, and renders a redacted preview before anything is sent. For agents operating autonomously, that's the difference between a mistake and a _previewed_ mistake.

## Command discovery: you don't memorize 2,900 commands

The obvious objection to a 2,900-command CLI is that nobody can hold that in their head. Cloudflare's answer is `cf cli search`, which runs entirely locally with no credentials required:

```bash
cf cli search "create a DNS record"
```

It returns up to five matching commands, ranked by their API description and parameters[reference:8]. For an agent, that's the whole discovery mechanism — describe the task in plain language, get the command, inspect it with `cf schema`, preview with `--dry-run`, then run it. No prior knowledge of `cf` required.

For humans, there's also `cf schema <command>` to inspect the exact API path, parameters, and body fields, and `cf docs search "<query>"` to search Cloudflare's live documentation from the terminal.

## Build once, deploy the same artifact

CI pipelines have historically rebuilt the Worker for every environment. `cf` introduces **Build Output v1**, which writes a standardized artifact to `.cloudflare/output/v1/`:

```bash
cf build                        # writes the artifact
cf deploy --prebuilt --dry-run  # validate without credentials
cf deploy --prebuilt            # deploy the exact artifact you validated
```

The same artifact can be consumed by `cf deploy`, `cf previews deploy`, `cf workers versions create`, and `cf workers triggers deploy`[reference:9]. The pipeline builds once, validates without credentials, then deploys exactly what it tested. That eliminates the class of bugs where a staging build and a production build differ subtly because something in the environment shifted between them.

There's also account mismatch protection now: `cf deploy` fails before sending any API request if `CLOUDFLARE_ACCOUNT_ID` differs from the account recorded in the Build Output[reference:10]. That's a guardrail against the "deployed to the wrong account" incident.

## Vite 8 is the default, with esbuild as fallback

New projects created with `cf init` use **Vite+**, which bundles Vite 8 with formatting, linting, type checking, and tests that run in the Workers runtime. Vite 8 uses Rolldown as its bundler, which Cloudflare cites as **10–30x faster than Rollup** in Rolldown's benchmarks[reference:11].

If your existing Worker doesn't use Vite, `cf` falls back to Wrangler's esbuild bundler automatically. You don't have to rewrite your build pipeline on day one — the migration is incremental.

If you've been following the build tooling story, this is the same shift we covered in our [Webpack vs Vite](/blog/webpack-vs-vite) comparison, arriving at the Cloudflare platform layer.

## Migrating: one command, with a dry run

The migration itself is genuinely simple.

```bash
cf migrate --dry-run   # inspect the planned changes
cf migrate             # run it
```

`cf migrate` converts `wrangler.jsonc` or `wrangler.toml` into `cloudflare.config.ts`, preserving Worker name, bindings, resource IDs, routes, and triggers. It runs framework detection and project setup automatically, and it lists any remaining steps to finish by hand[reference:12].

Cloudflare publishes a migration prompt for coding agents that handles the follow-up work: resolving TODO comments in `cloudflare.config.ts`, updating `package.json` scripts from `wrangler dev` to `cf dev`, and updating CI workflows.

**Before you run it:**

- **Check your Node version.** `cf` requires Node.js **22.18 or later**. Bun is not supported[reference:13]. If your team runs Bun, that's a blocker until support lands — see our [Bun vs Node performance](/blog/bun-vs-node-performance) comparison for the broader tradeoff.
- **Expect a name collision.** The npm package installs both `cf` and `cloudflare` as commands, because a tool named `cf` may already exist on your PATH (Cloudflare's own tooling uses `cloudflare` as the fallback)[reference:14].
- **Know the renamed commands.** If you're upgrading from a release candidate, several generated commands were renamed without aliases: `cf dns records batch` → `cf dns records bulk-apply`, `cf hyperdrive update` → `cf hyperdrive edit`, and the `cf vectorize` commands were restructured under `cf vectorize vectors`[reference:15].

## A real story: the config file that had drifted for two years

A team I worked with ran a Workers API with three environments — development, staging, and production. The `wrangler.jsonc` had three `env` blocks, each a near-copy of the others with different resource IDs. Over two years, they'd drifted.

Staging had a KV binding that production didn't. Production had a queue trigger that staging was missing. Nobody noticed until a feature that worked perfectly in staging failed in production because the queue wasn't wired up. The fix took ten minutes; finding it took a day.

We migrated to `cloudflare.config.ts` with a single `defineConfig` function that branches on `mode`. Every binding is declared once. The environment-specific values are a ternary. The drift is structurally impossible now, because there's only one place to declare a binding.

The migration took about four hours, most of it spent resolving TODO comments that `cf migrate` had flagged. The config file went from 340 lines to 95.

The lesson: the typed config isn't just about autocomplete. It's about making the _shape_ of every environment identical by construction, so divergence can't happen quietly.

## Where the rough edges are

This is a 1.0, and it shipped five days ago. Some things to know:

**The ecosystem is still catching up.** Tutorials, blog posts, Stack Overflow answers, and third-party guides are overwhelmingly written for Wrangler. When something breaks, you're more likely to find an answer for the old tool than the new one. Cloudflare's docs are thorough, but community coverage lags.

**The Wrangler sunset isn't a date yet.** Cloudflare's stated direction is that after the beta period ends, Wrangler will publish one final major version and point users toward `cf`[reference:16]. There's no hard deprecation date published. That's good for teams that need time, and bad for teams that want a deadline to plan against.

**The command rename surface is real.** 2,900 generated commands means some names are less intuitive than the hand-written ones they replace. `cf cli search` and `cf schema` are the mitigation, but they're new habits to build.

**Node 22.18+ is a hard floor.** If you're on an older LTS, you upgrade Node before you upgrade the CLI. Bun users are blocked entirely for now.

## Should you migrate now?

**Migrate now if:**

- You're starting a new Cloudflare project. `cf` is the documented default.
- You have CI pipelines that rebuild per environment — Build Output v1 is a genuine improvement.
- You have multi-environment configs that have drifted, or that you've been maintaining by hand.
- Your team uses coding agents for infrastructure work. This is the CLI they're designed for.

**Wait if:**

- You're mid-release and can't absorb the config migration.
- You depend on a Wrangler-specific plugin or workflow that hasn't been verified against `cf` yet.
- You're on Bun and can't switch runtimes.

**The middle path:** run `cf migrate --dry-run` today, read the diff, and decide from there. It costs nothing and tells you exactly how much work the migration is for your specific project. That's better information than any comparison article can give you.

## Wrapping up

Cloudflare CLI 1.0 is a rare thing: a major tool replacement driven by a change in _who_ uses the tool, not just how they use it. The agent usage numbers made Wrangler's hand-built, inconsistently-named command surface untenable. Generating 2,900+ commands from the API schema, making JSON the default, and moving config into TypeScript are all consequences of that shift.

For human developers, the practical wins are the typed config, the local command search, the build-once-deploy-artifact pipeline, and Vite 8 as the default bundler. For agents, the win is that the CLI is navigable without prior knowledge.

The migration is a one-command start with a dry run that shows you the scope. That's about as low-risk as a CLI migration gets.

For the tooling layers around this, see our [npm vs pnpm vs yarn](/blog/npm-vs-pnpm-vs-yarn-2026) comparison for the package manager side and our [TypeScript 7 migration guide](/blog/typescript-7-go-rewrite-migration-guide) if you're also planning a compiler upgrade. If you're new to the mental model of how these tools stack up, our [is Tailwind a build tool?](/blog/is-tailwind-css-a-build-tool) post maps the layers.

## Frequently asked questions

### What is Cloudflare CLI (cf)?

`cf` is Cloudflare's command-line interface for its public API and for Workers projects. It shipped as version 1.0 on December 8, 2026, with more than 2,900 commands generated from Cloudflare's OpenAPI schemas. It replaces Wrangler as the recommended default CLI.

### Is Wrangler deprecated?

Cloudflare has stated that Wrangler will publish one final major version after the beta period and point users toward `cf`, but no hard deprecation date has been published. `cf` is now the recommended default for all projects, new and existing.

### What's the difference between cf and Wrangler?

Wrangler has ~280 hand-built commands with inconsistent naming across product teams. `cf` has 2,900+ commands generated from the API schema, JSON as the default output, `--dry-run` on every API command, TypeScript configuration via `cloudflare.config.ts`, and natural-language command discovery via `cf cli search`.

### How do I migrate from Wrangler to cf?

Run `cf migrate --dry-run` to inspect the planned changes, then `cf migrate`. It converts your Wrangler config into `cloudflare.config.ts`, preserving Worker name, bindings, resource IDs, routes, and triggers. You'll need to update `package.json` scripts and CI workflows that call `wrangler dev`, `wrangler deploy`, or `wrangler types`.

### What Node version does cf require?

Node.js 22.18 or later. Bun is not supported as of `cf` 1.0.

### Why is my `cf` command not found?

The npm package installs two equivalent commands: `cf` and `cloudflare`. If another tool named `cf` is already on your PATH, use `cloudflare` instead.

### What is cloudflare.config.ts?

It's the new TypeScript-based configuration format that replaces `wrangler.jsonc` and `wrangler.toml`. It's type-checked, infers your Worker's `env` types directly from the entrypoint import, supports real TypeScript logic (imports, helpers, async values), and uses modes instead of duplicated `env` blocks.

### What is `cf cli search`?

A local, credential-free command that takes a plain-language description of a task and returns up to five matching commands, ranked by API description and parameters. It's how agents discover commands without loading thousands of operations into context.

### What is Build Output v1?

A standardized build artifact written to `.cloudflare/output/v1/` by `cf build`. It can be consumed by `cf deploy`, `cf previews deploy`, `cf workers versions create`, and `cf workers triggers deploy` with `--prebuilt`, so a CI pipeline can build once, validate without credentials, and deploy the exact artifact it tested.

### Why did Cloudflare replace Wrangler with cf?

Agent usage of Wrangler grew from single digits in 2025 to 48% by the end of September 2026. Wrangler's ~280 hand-built commands had inconsistent naming across product teams, and many didn't support `--json`. Generating commands from the API schema solved both problems at once.

### Does cf work with Vite?

Yes. `cf init` scaffolds new projects with Vite+, which includes Vite 8 with the Rolldown bundler, plus formatting, linting, type checking, and tests that run in the Workers runtime. Existing Workers that don't use Vite are built with esbuild as a fallback.

### Can I use cf without migrating my project?

Yes. `cf` resource commands work in an existing Wrangler project without migration. But `cf init .`, `cf dev`, `cf build`, and `cf deploy` stop without modifying files when an unmigrated Wrangler config is present, so project-level commands require the migration.

---

_Migrating to Cloudflare CLI across multiple Workers projects, or want a second pair of eyes on your Build Output pipeline? Red Surge Technology modernizes deployment tooling without breaking CI. [Get in touch](/contact) to discuss your migration._
