---
title: "Git Rebase vs Merge vs Fast-Forward: The Complete Comparison (Including --ff-only)"
date: "2026-10-15T10:00:00.000Z"
excerpt: "Rebase, merge, fast-forward, and rebase --ff-only aren't four options—they're four different histories. Learn how each works, what 'rebase v. ff only' actually means, and how to pick a team workflow."
cover_image: "/images/blog/uploads/git-rebase-vs-merge-vs-fast-forward.webp"
seo_title: "Git Rebase vs Merge vs Fast-Forward vs --ff-only: Complete Guide"
seo_description: "Git rebase vs merge vs fast-forward vs rebase --ff-only compared. Covers the commit history each produces, the real workflows teams use, and how 'rebase v. ff only' is different from regular rebase."
author_name: "Collin Stewart"
last_modified: "2026-12-07T10:00:00.000Z"
tags:
  - Git
  - Version Control
  - Workflow
  - Web Development
  - Collaboration
category: "Web Development"
reading_time: 16
featured: false
no_index: false
---

Most Git tutorials explain rebase, merge, and fast-forward as if they're three equal options. They're not. They're different answers to one question most developers never consciously ask: _what should the commit history look like after this branch is integrated?_

There's also a fourth option that gets skipped in most comparisons and shows up in search as **"rebase v. ff only"** — the `--ff-only` flag applied on top of a rebase. It's not the same thing as a regular rebase, and confusing the two causes real problems.

This page covers all four. Fast-forward, merge, rebase, and `rebase --ff-only`, with what each one produces, what it's for, and how real teams use them.

## Quick answer: the four options

| Command                               | What it produces                                 | When to use it                                    |
| ------------------------------------- | ------------------------------------------------ | ------------------------------------------------- |
| **`git merge`** (default)             | Merge commit, branch structure preserved         | When you want a full record of history            |
| **`git merge --ff`**                  | Fast-forward if possible, merge commit otherwise | When linear history is preferred but not required |
| **`git merge --ff-only`**             | Fast-forward only, refuses if impossible         | When you want strict linear history, no merges    |
| **`git rebase`**                      | Replays commits onto a new base                  | When you want to clean up before merging          |
| **`git rebase --ff-only` equivalent** | Rebase, then merge with `--ff-only`              | When you want rebase + linear history enforced    |

The confusing part is that "`rebase --ff-only`" isn't a real flag on `git rebase`. What people mean when they search "rebase v. ff only" is: **rebase the branch onto the target, then fast-forward the target to the rebased branch.** That combination is different from a plain rebase, and different from a plain `--ff-only` merge.

## What fast-forward actually is

Fast-forward is the simplest integration. When the target branch hasn't changed since your feature branch was created, Git can just move the target branch's pointer forward to your latest commit. No new commit is created. No branch structure is recorded. The commits just... appear on the target.

```bash
git checkout main
git merge feature
# Fast-forward
# Updating a1b2c3d..e5f6g7h
```

The result is a linear history. `git log --oneline` shows a straight line. There's no indication a feature branch ever existed.

The catch: fast-forward only works when the target hasn't moved. In active teams where `main` changes frequently, you rarely get a clean fast-forward. You have to rebase first, then fast-forward. That combination is what most "rebase workflow" teams actually use.

## What --ff-only actually does

`--ff-only` is a _safety flag_ on `git merge`. It tells Git: refuse to merge if a fast-forward isn't possible.

```bash
git checkout main
git merge --ff-only feature
# If main has moved since feature branched: "fatal: Not possible to fast-forward, aborting."
# If main hasn't moved: fast-forwards cleanly
```

That's the entire behavior. It doesn't do anything extra — it just prevents the fallback to a merge commit that the default `git merge` would do.

The confusion is that `--ff-only` is often used _after_ a rebase. The workflow is:

1. Rebase your feature branch onto `main` so it's caught up.
2. Merge with `--ff-only` so the integration is guaranteed to be linear.

Step 1 (rebase) makes step 2 (fast-forward) possible. Without the rebase, `--ff-only` would just fail.

## What "rebase v. ff only" actually means

When you see the search "rebase v. ff only," it usually means someone is trying to choose between:

**Option A: Regular rebase.** Rebase your branch onto main, then merge. Depending on your team's setup, the merge might create a merge commit, or it might fast-forward.

**Option B: Rebase + `--ff-only`.** Rebase your branch onto main, then merge with `--ff-only` so it _must_ fast-forward. If the rebase didn't fully catch you up, the merge fails loudly.

The practical difference: `--ff-only` is the enforcement mechanism. Rebase does the work; `--ff-only` guarantees the result is linear.

```bash
# Regular rebase workflow (no enforcement)
git checkout feature
git rebase main
git checkout main
git merge feature         # creates merge commit if main moved

# Rebase + --ff-only workflow (enforced linear)
git checkout feature
git rebase main
git checkout main
git merge --ff-only feature   # fails if not possible, succeeds if linear
```

Most teams that adopt the rebase workflow pair it with `--ff-only` to prevent accidental merge commits. That's the "rebase v. ff only" comparison most searchers are actually making.

## How merge and rebase produce different history

The mechanics are covered in our [rebase vs merge](/blog/git-rebase-vs-merge) guide, so I'll be brief here. What matters is the shape of history each produces.

Suppose `main` has commits A, B, C, and your feature branch has D, E, F on top of B.

**After merge:**

```
A --- B --- C --- M  (main)
       \         /
        D --- E --- F  (feature)
```

**After rebase + fast-forward:**

```
A --- B --- C --- D' --- E' --- F'  (main)
```

The `'` marks indicate new commit hashes. The commits are the same changes, but they're different commits because their parent is different.

The difference is not cosmetic. It affects:

- **`git bisect` behavior.** Linear history is predictable. Merge history requires choosing a parent at each merge.
- **`git log` readability.** Linear reads like a narrative. Merge shows structure but is noisier.
- **Revertability.** Reverting a merge commit is one operation. Reverting a rebased set requires reversing each commit or squashing.
- **Blame attribution.** Rebase preserves the author of each commit. Merge preserves the committer of the merge commit, but the underlying commits keep their original authorship in both cases.

## The three real team workflows

Most teams settle into one of three workflows. Each uses these commands differently.

### Workflow 1: Merge commit

The default in most organizations. Developers create feature branches, push commits freely, and merge into `main` with a merge commit.

**The flow:**

1. Create feature branch off `main`.
2. Commit freely—no discipline required.
3. Open a pull request.
4. Merge via the platform's "Create a merge commit" option.

**What history looks like:** `main` is a series of merge commits, each marking one feature branch. The graph shows branch structure.

**Why teams choose it:** Non-destructive, easy to understand, never rewrites shared history. New developers don't have to learn rebase.

**The tradeoff:** `main` history becomes noisy. Half the commits are merge commits. `git bisect` requires choosing a parent at each merge.

### Workflow 2: Rebase + fast-forward (with `--ff-only`)

For teams that want strict linear history. Developers rebase their branches against `main`, then merge with `--ff-only` to enforce linearity.

**The flow:**

1. Create feature branch off `main`.
2. Commit freely during development.
3. Interactive rebase to clean up (squash WIPs, reword messages, reorder).
4. Rebase against `main` to catch up.
5. Push with `--force-with-lease`.
6. Open the PR.
7. Merge with `--ff-only` (or the platform's "fast-forward only" option).

**What history looks like:** `main` is a straight line of well-named commits. No merge commits.

**Why teams choose it:** The history reads like a story. `git log --oneline` is genuinely useful. `git bisect` is trivial.

**The tradeoff:** Every developer has to learn rebase. Rebasing shared branches is forbidden. Force-pushing is part of the workflow.

The full mechanics are in our [git rebase tutorial](/blog/git-rebase-tutorial).

### Workflow 3: Squash and merge

The middle ground. Developers commit freely, and the platform squashes all commits into a single commit on `main` at merge time.

**The flow:**

1. Create feature branch.
2. Commit freely.
3. Open a PR.
4. Merge via the platform's "Squash and merge" option.

**What history looks like:** `main` is a linear sequence of single commits, one per PR. Individual commits from the branch are gone.

**Why teams choose it:** No rebase required. `main` stays clean. Each commit represents a logical unit (the PR), which makes reverting easy.

**The tradeoff:** Granular commit history is lost. `git bisect` is less precise.

## Comparing the workflows

| Workflow                 | `main` history                | Skill required | Rebase needed | Revert granularity   |
| ------------------------ | ----------------------------- | -------------- | ------------- | -------------------- |
| **Merge commit**         | Branching graph               | Low            | No            | Per-PR or per-commit |
| **Rebase + `--ff-only`** | Linear, one commit per change | High           | Yes           | Per-commit           |
| **Squash + merge**       | Linear, one commit per PR     | Low            | No            | Per-PR only          |

Most teams I've worked with end up on squash + merge because it balances simplicity and cleanliness. Smaller, Git-savvy teams go further and adopt rebase + fast-forward. Larger teams stick with merge commits for safety.

## Configuring your platform

The workflows aren't just about commands—they're about the defaults you set on GitHub, GitLab, and Bitbucket.

**GitHub.** Repository settings let you allow or disable merge commits, squash merges, and rebases. The default is all three. Most teams configure "Allow squash merging" as the only option.

**GitLab.** Merge methods set at the project level: merge commit, merge commit with semi-linear history, or fast-forward merge. For rebase + fast-forward, choose "Fast-forward merge" with "Squash commits when merging" enabled if you want both linear history and per-PR commits.

**Bitbucket.** The most granular options: merge commit, fast-forward, fast-forward only, rebase + merge, rebase + fast-forward, squash, and squash + fast-forward only. For the rebase workflow, choose "Rebase, fast-forward." For squash, choose "Squash, fast-forward only."

We covered these in more detail in our [Bitbucket/GitLab rebase vs merge](/blog/bitbucket-gitlab-rebase-vs-merge) guide.

## A real story: rolling out rebase across a team

A few years ago, I joined a team that had been using merge commits for years. Their `main` branch was 3,000 commits deep, half of them merge commits. `git log --oneline | wc -l` looked like a phone number. Nobody could tell what shipped last week without digging.

We proposed switching to rebase + fast-forward with `--ff-only`. The pitch: linear history, readable log, easy bisect. The response was mixed.

We ran a month-long trial. We configured Bitbucket to use "Rebase, fast-forward" for merges to `main` and documented the workflow. Team rules: no rebasing shared branches, no force-pushing to `main`, always `--force-with-lease` on feature branches.

The first two weeks were rough. Developers hit the "behind on main" state often, and the answer was always "rebase your branch." Somebody would forget and try to merge, and the platform would reject it. Real learning curve.

By week three, the rebases became second nature. The `main` history started to look linear. By the end of the month, `git log --oneline` on `main` was a clean sequence of descriptive commits. The team voted to keep it.

The lesson: the migration is disruptive, but the destination is worth it—if the team is willing to invest. For teams that aren't, squash-and-merge gets you 80% of the benefit with 20% of the disruption.

## Choosing your workflow

**If your team is small (1–5) and comfortable with Git:** Use rebase + `--ff-only`. Clean history, manageable learning curve.

**If your team is growing (5–20) or includes less-experienced developers:** Use squash + merge. Pragmatic middle ground.

**If your team is large, distributed, or has compliance requirements:** Use merge commits. Non-destructive, safe at scale.

**If you're unsure:** Start with squash + merge. Easy to switch later.

Document whichever you choose. Write it in the contributing guide. Set platform defaults to match. Ambiguity is the source of most Git friction.

## Common mistakes to avoid

**Rebasing shared branches.** The cardinal sin. If anyone else has pulled your branch, don't rebase it.

**Force-pushing without `--force-with-lease`.** `--force` overwrites whatever's on the remote. `--force-with-lease` checks the remote hasn't changed since you last fetched.

**Confusing `--ff` and `--ff-only`.** `--ff` fast-forwards when possible and creates a merge commit when not. `--ff-only` refuses entirely when not possible. They're different flags with different behavior.

**Using `--ff-only` without rebasing first.** If `main` has moved since you branched, `--ff-only` will fail. That's the point—but it means the workflow requires rebasing first.

**Squashing and losing authorship.** Platform squash buttons attribute the squashed commit to whoever runs the squash. Use interactive rebase with `squash` and `reword` to preserve original authorship.

**Mixing workflows inconsistently.** Pick one workflow and stick to it. Inconsistent history is worse than imperfect history.

## Wrapping up

Git rebase, merge, fast-forward, and `--ff-only` produce four different outcomes. Fast-forward is the simplest, but only works when the target hasn't moved. Merge preserves structure but adds noise. Rebase produces clean linear history at the cost of rewriting commits. And `--ff-only` is the enforcement flag that prevents accidental merge commits when you're using the rebase workflow.

The real-world workflows built on these commands—merge commit, rebase + fast-forward, squash + merge—each serve different team sizes and skill levels. The "rebase v. ff only" comparison usually means "should I rebase and then use `--ff-only`, or just rebase normally?" The answer is that `--ff-only` enforces the linearity that rebase produces. If you're already rebasing, using `--ff-only` is the correct complement.

For deeper dives, see our [rebase vs merge](/blog/git-rebase-vs-merge) comparison for fundamentals, our [rebase tutorial](/blog/git-rebase-tutorial) for hands-on practice, and our [Bitbucket/GitLab guide](/blog/bitbucket-gitlab-rebase-vs-merge) for platform configuration.

Now go make your `git log` something you don't dread reading.

## Frequently asked questions

### What's the difference between git rebase and git merge?

`git merge` creates a new merge commit with two parents, preserving the branch structure. `git rebase` replays your commits onto the target branch, producing a linear history with new commit hashes. Merge is non-destructive; rebase rewrites history.

### What does --ff-only mean?

`--ff-only` is a flag on `git merge` that refuses to merge if a fast-forward isn't possible. It prevents the fallback to a merge commit that the default `git merge` would do. Used after a rebase, it enforces linear history.

### What's the difference between --ff and --ff-only?

`--ff` (the default) fast-forwards when possible and creates a merge commit when not. `--ff-only` refuses entirely when fast-forward isn't possible. `--ff` is a fallback; `--ff-only` is a strict requirement.

### What does "rebase v. ff only" mean?

It usually means someone is comparing "just rebase" against "rebase and then merge with `--ff-only`." The second option is stricter: it guarantees the result is linear, because `--ff-only` fails if it isn't. Most teams using the rebase workflow pair it with `--ff-only` for that reason.

### Is rebase dangerous?

Rebase is dangerous on shared branches. If anyone else has pulled your branch, rebasing it rewrites history that other people depend on. On your own feature branches, before anyone else pulls them, rebase is safe and often preferred.

### What's the difference between git merge and git rebase for a team?

Merge preserves history, including every branch and merge point. Rebase produces a linear history that looks like no branch ever existed. Merge is safer for teams; rebase is cleaner. Most teams choose based on how much they value commit history granularity versus readability.

### Should I use --ff-only with rebase?

Yes, if you want to guarantee linear history. `--ff-only` prevents accidental merge commits when the rebase didn't fully catch you up. It fails loudly instead of silently creating a merge commit.

### What's the difference between squash and merge?

Squash and merge takes all commits on a feature branch and combines them into a single commit on the target branch. Merge commits preserve all individual commits plus a merge commit. Squash produces cleaner history at the cost of granular detail.

### What's the best workflow for a team?

It depends on team size and Git skill level. Small, Git-savvy teams often prefer rebase + `--ff-only` for the cleanest history. Larger or mixed-skill teams typically use squash + merge. Very large or compliance-heavy teams often stick with merge commits for the complete audit trail.

### Can I switch workflows later?

Yes. Switching from merge commits to squash + merge is easy: just change the platform default. Switching from squash + merge to rebase + `--ff-only` is also straightforward. Switching from a linear history to merge commits is possible but the history becomes mixed going forward—past history doesn't change.

---

_Need help standardizing your team's Git workflow or migrating to a cleaner history? Red Surge Technology helps teams adopt version control practices that scale. [Get in touch](/contact) to discuss your workflow._
