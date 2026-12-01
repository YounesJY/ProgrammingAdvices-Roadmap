# Git Merge Strategies: Fast-Forward, Three-Way, Rebase, Squash

## 1. The Core Question

All four strategies integrate changes from one branch into another. They differ in **<mark>what <u>the resulting history</u> looks like</mark>** and **<mark>what <u>information</u> is preserved</mark>**. Choosing one is **<mark>a <u>history-design</u> decision</mark>**, not a syntax choice.

| Strategy        | What it produces                                                                  | Preserves branch topology?    |
| --------------- | --------------------------------------------------------------------------------- | ----------------------------- |
| Fast-forward    | Moves the pointer; **<mark>no new commit</mark>**                                 | No (branch line disappears)   |
| Three-way merge | **<mark>A new merge</mark>** commit **<mark>with two parents</mark>**             | Yes                           |
| Rebase          | Replays commits onto **<mark>a new base</mark>**; **<mark>new commit IDs</mark>** | No (linear history)           |
| Squash          | **<mark>One</mark>** new commit **<mark>containing all changes</mark>**           | No (branch commits discarded) |

---

## 2. Fast-Forward Merge

### What it is

A fast-forward happens when **<mark>the target branch</mark>** has **<mark><u>no new commits</u></mark>** since the source branch diverged. The target pointer **<mark>simply <u>moves forward</u></mark>** to the source tip. **<mark><u>No merge commit</u> is created</mark>** .

```
Before:   main: A---B
                     \
          feature:    C---D

After:    main: A---B---C---D   (main pointer moved to D)
```

### Why it exists

**<mark>It is <u>the cheapest possible integration</u></mark>**: no new object, no conflict resolution, no merge commit. It is only possible when the histories are strictly linear — the source branch is *ahead of* the target, **<mark>not divergent from it</mark>**.

### When to use it

- **<mark><u>Solo work</u> on <u>short-lived branches</u></mark>**, where linear history is desirable and no record of the branch is needed.
- **After a rebase**, when you want the trunk to absorb the rebased branch cleanly .

### The catch

There is **<mark>no merge commit</mark>**, so history shows **<mark><u>no evidence</u></mark>** that a branch ever existed. For a team that **<mark>wants an <u>audit trail</u></mark>** of "when did this feature land," **<mark>fast-forward <u>erases</u> that signal</mark>**. Also, no opportunity to review the merge itself — the changes are adopted exactly as committed on the branch .

---

## 3. Three-Way Merge (True Merge)

### What it is

**<mark>When <u>both branches</u> <u>have diverged</u></mark>**, Git performs a three-way merge using **<mark><u>three snapshots</u></mark>**: the common ancestor, the target tip, and the source tip . It creates a **<mark><u>merge commit</u></mark>** with two parents.

```
Before:   main:    A---B---E
                        \
          feature:       C---D

After:    main:    A---B---E-------M
                        \         /
          feature:       C---D---
```

### Why it exists

It is **<mark><u>the only strategy</u></mark>** that **<mark>preserves <u>the exact history </u>of <u>both lines</u> of development</mark>** and records the integration as **<mark>an <u>explicit event</u></mark>** . The merge commit's two parents encode "these two lines of work were combined here."

### When to use it

- **Shared branches** where the branch's existence matters (feature branches under review, release branches).
- When you want **<mark>an <u>explicit record</u> of integration</mark>** — the merge commit is a checkpoint .
- When `--no-ff` is used deliberately to force a merge commit even when fast-forward is possible .

### The catch

History becomes a **<mark><u>non-linear</u> graph</mark>**. As branches multiply, `git log` becomes **<mark>harder to read</mark>**. **<mark>This is the problem <u>squash and rebase</u> <u>exist to solve</u> </mark>**.

---

## 4. Rebase

### What it is

Rebase takes the commits unique to your branch and **<mark><u>replays them</u> onto a <u>new base</u></mark>**, creating **<mark><u>new commits</u> with <u>new IDs</u></mark>**. **<mark>The original commits <u>are abandoned</u></mark>** .

```
Before:   main:    A---B---E
                        \
          feature:       C---D

After:    main:    A---B---E
                              \
          feature:             C'---D'   (new IDs)
```

### Why it exists

It produces a **<mark><u>linear history</u></mark>** as if the feature work had been done on top of the latest trunk all along. This makes `git log` **<mark><u>readable</u> and makes the eventual <u>merge a fast-forward</u></mark>** .

### When to use it

- **<mark>Local, un-pushed branches</mark>** that need to catch up with the trunk before a PR.
- **Cleaning up local commit history** before sharing (interactive rebase can reorder, squash, or reword commits) .
- When the project's contribution model expects a clean, linear patch series .

### The rule that matters

**<mark><u>Never rebase</u> a branch that <u>others have pulled</u>.</mark>** Rebase rewrites commit IDs. If a collaborator based work on the old commits, their history diverges from yours, and reconciling requires a force-push that overwrites their view .

The practical rule: **<mark><u>rebase only</u> <u>your own</u> <u>un-shared work</u>.</mark>** Once a branch is pushed and someone else may have pulled it, use merge instead.

---

## 5. Squash Merge

### What it is

Squash takes **<mark>all changes</mark>** from a branch and **<mark><u>condenses them</u></mark>** into **<mark><u>one</u> new commit</mark>** on the target. The branch's individual commits **<mark><u>are discarded</u></mark>**; the squash commit does not reference the branch .

```
Before:   main:    A---B---E
                        \
          feature:       C---D---F

After:    main:    A---B---E---S   (S contains C+D+F changes, no branch history)
```

### Why it exists

It gives the trunk a **<mark><u>clean</u>, <u>one-commit-per-feature</u> history</mark>** without demanding that contributors clean up their branch before merging. **<mark>Contributors can commit <u>messily</u>; the trunk stays <u>tidy</u></mark>** .

### When to use it

- **PR-based workflows** where the trunk's readability matters more than preserving every WIP commit.
- When the branch's commit history is noise (fixups, "wip", "typo") and only the net change matters.
- When you want **<mark>one revertable unit per feature</mark>** — reverting `S` undoes the whole feature cleanly.

### The catch

The branch's commit history is **<mark><u>gone</u> from the trunk</mark>**. You cannot bisect through the intermediate steps, and the individual commits are unreachable from `main`. Delete the source branch after squash-merging; keeping it is confusing because it has no merge relationship with the trunk .

---

## 6. Decision Table

| Situation                                            | Strategy                    | Why                                             |
| ---------------------------------------------------- | --------------------------- | ----------------------------------------------- |
| Solo branch, linear, no review needed                | Fast-forward                | Cheapest, cleanest                              |
| Feature branch, PR reviewed, want integration record | Three-way merge (`--no-ff`) | Preserves branch topology and review checkpoint |
| Local branch behind trunk, not yet pushed            | Rebase                      | Linear history, clean PR                        |
| Branch already pushed and shared                     | **Never rebase**            | Rewrites shared history; use merge              |
| PR with messy WIP commits, trunk must stay clean     | Squash merge                | One commit per feature, trunk linear            |
| Need to revert the entire feature later              | Squash merge                | One revert undoes everything                    |

---

## 7. The Underlying Principle

Each strategy answers a different question:

| Strategy        | Question it answers                                                            |
| --------------- | ------------------------------------------------------------------------------ |
| Fast-forward    | "Can I move this pointer without creating anything new?"                       |
| Three-way merge | "How do I combine two divergent lines and record that I did?"                  |
| Rebase          | "How do I make my work look like it was done on top of the latest trunk?"      |
| Squash          | "How do I take only the net effect of this branch and leave the noise behind?" |

The choice is not about correctness. It is about **<mark><u>what history</u> you want to leave behind</mark>** and **<mark>who else <u>depends</u> on that history</mark>**.

---

📌 **Summary**

| Question                  | Answer                                                                                               |
| ------------------------- | ---------------------------------------------------------------------------------------------------- |
| Fast-forward?             | Pointer moves forward; no merge commit; only when target has no new commits                          |
| Three-way merge?          | Creates a merge commit from three snapshots; preserves branch topology and integration record        |
| Rebase?                   | Replays commits onto a new base; linear history; **never on shared branches**                        |
| Squash?                   | Condenses all branch changes into one commit on target; trunk stays linear; branch history discarded |
| When to merge vs rebase?  | Merge shared branches; rebase only local un-pushed work                                              |
| When to squash?           | PR workflows where trunk readability > preserving WIP commits; one revertable unit per feature       |
| What's the real decision? | Not correctness — what history you want, and whether others depend on it                             |
