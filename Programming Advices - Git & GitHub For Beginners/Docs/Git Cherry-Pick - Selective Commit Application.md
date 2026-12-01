# Git Cherry-Pick: Selective Commit Application

## 1. The Core Question

Merge, rebase, and cherry-pick all move changes between branches. What makes cherry-pick different: **<mark>it operates on <u>a single commit</u>, not a branch</mark>**.

| Strategy    | Scope        | What it moves                                                    |
| ----------- | ------------ | ---------------------------------------------------------------- |
| Merge       | Branch-level | All commits from one branch into another                         |
| Rebase      | Branch-level | All unique commits, replayed onto a new base                     |
| Cherry-pick | Commit-level | One (or a few) specific commits, applied onto the current branch |

This distinction is the entire reason cherry-pick exists. When you need ***<mark><u>one change</u></mark>*** from a branch but not the rest, **<mark>merge and rebase are <u>the wrong tools</u></mark>** .

---

## 2. What Cherry-Pick Does Under the Hood

`git cherry-pick <commit>` takes the **<mark>change introduced by that commit</mark>** (its diff against its parent), applies it to your current `HEAD`, and creates a **<mark>new commit</mark>** with a **<mark>new SHA</mark>** .

```
Before:   main:    A---B---E
                        \
          feature:       C---D

git switch main
git cherry-pick C

After:    main:    A---B---E---C'
                        \
          feature:       C---D
```

`C'` has the same *content change* as `C`, but a different parent (`E` instead of `B`), a different timestamp, and therefore a different hash .

### Key mechanical facts

| Fact                                  | Implication                                                               |
| ------------------------------------- | ------------------------------------------------------------------------- |
| A new commit is created               | The original commit is **<mark>untouched</mark>**; both exist in the repo |
| The new SHA differs from the original | Git **<mark>does not</mark>** treat them as "the same commit" later       |
| The working tree must be clean        | Cherry-pick **<mark>requires</mark>** no uncommitted changes              |
| Conflicts are possible                | Resolved like a merge conflict; `CHERRY_PICK_HEAD` tracks the source      |
| Use `-x` to record origin             | Appends `(cherry picked from commit ...)` to the message                  |

---

## 3. Why It Exists — The Use Cases

### 3.1 Backporting a fix to a release branch

**<mark>This is <u>the canonical use case</u></mark>**. A bug is fixed on `main`. The same fix must reach `release/2.4`, but `main` contains months of new features that must **not** go to the release branch. Merge would drag everything; **<mark>cherry-pick moves <u>exactly the fix</u></mark>** .

```bash
git switch release/2.4
git cherry-pick -x 9f2c1ab
```

The `-x` flag **<mark><u>records where</u> the fix <u>came from</u></mark>** — essential for future debugging .

### 3.2 Recovering commits from the wrong branch

You committed a change to `develop` **<mark>that belonged on</mark>** `feature/login`. Cherry-pick it onto the correct branch, then reset the wrong branch .

### 3.3 Applying a hotfix to multiple branches

A critical fix must reach `main`, `release/2.4`, and `release/2.3`. Cherry-pick the single fix commit onto each .

### 3.4 Selective feature extraction

A branch contains three commits: two experimental changes and one isolated refactor you need now. **<mark><u>Cherry-pick the refactor</u>; <u>leave the rest</u></mark>** .

---

## 4. The Cost — What Cherry-Pick Breaks

### 4.1 Duplicate commits (the main hazard)

Because cherry-pick creates a **<mark>new commit</mark>**, the same logical change can exist twice in the repository with different SHAs. When the source branch is later merged into the target, Git does **<mark>not</mark>** recognize the cherry-picked commit as already applied — it sees two unrelated commits that happen to change the same lines .

```
main:    A---B---E---C'   ← C' is the cherry-pick
              \
feature:       C---D

git merge feature
# Result: merge succeeds, but history now contains BOTH C and C'
```

**Why this matters:**

| Risk                       | Detail                                                                        |
| -------------------------- | ----------------------------------------------------------------------------- |
| Duplicate history          | The same change appears twice in `git log`; bisect and blame become confusing |
| Repeated side effects      | If the commit runs a migration or config change, CI/CD may execute it twice   |
| Rebase confusion           | A later rebase may skip or re-apply the change unpredictably                  |
| No automatic deduplication | Merge does not compare diffs; it compares commit ancestry                     |

### 4.2 Loss of bisectability

Cherry-picked commits are not reachable from the original branch's history. If a bug is introduced by a cherry-pick, `git bisect` on the source branch **<mark>will not find it</mark>** .

### 4.3 Context mismatch

The cherry-picked commit was written against a different parent. It may apply cleanly but be semantically wrong — a function it depends on may have changed on the target branch.

---

## 5. Cherry-Pick vs Merge vs Rebase

| Dimension           | Cherry-Pick                                           | Merge                          | Rebase                                |
| ------------------- | ----------------------------------------------------- | ------------------------------ | ------------------------------------- |
| Scope               | One commit                                            | Whole branch                   | Whole branch                          |
| History             | Non-linear, duplicate SHAs possible                   | Non-linear, preserves topology | Linear, rewrites SHAs                 |
| When to use         | Backport, wrong-branch recovery, selective extraction | Integrating a finished branch  | Cleaning local history before sharing |
| Shared branch safe? | Yes (creates new commit, doesn't rewrite)             | Yes                            | **No** (rewrites SHAs)                |
| Primary risk        | Duplicate commits                                     | Noisy history                  | Breaking collaborators' history       |

**The rule:** cherry-pick is a **targeted tool**, not a workflow. If you find yourself cherry-picking many commits from the same branch, merge that branch instead .

---

## 6. Practical Rules

| Rule                                                                   | Why                                                                         |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Use `-x` when backporting                                              | Records the original SHA; future maintainers can trace the fix              |
| Never cherry-pick a merge commit without `-m`                          | Git cannot know which parent is the mainline; `-m 1` or `-m 2` specifies it |
| Avoid cherry-picking the same change to branches that will later merge | Creates duplicate commits and conflicting histories                         |
| Prefer merge for feature integration                                   | Cherry-pick scales poorly: 1 commit is fine, 10 is a warning, 50 is a merge |
| Clean working tree first                                               | Cherry-pick refuses to run otherwise                                        |
| Resolve conflicts on the cherry-picked branch, not the source          | The source branch is untouched; the conflict belongs to the new commit      |

---

📌 **Summary**

| Question                            | Answer                                                                                                                     |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| What does cherry-pick do?           | Applies the change from one commit onto the current branch as a new commit                                                 |
| Why use it?                         | Backport a fix, recover a wrong-branch commit, apply a hotfix to multiple branches, extract one change from a mixed branch |
| What does it cost?                  | Duplicate commits (same change, different SHA), confusing history, bisect confusion, potential repeated side effects       |
| When not to use it?                 | Integrating a feature branch (merge instead), moving many commits (merge or rebase instead)                                |
| What does `-x` do?                  | Records the original commit SHA in the new commit message — use it for backports                                           |
| Can you cherry-pick a merge commit? | Yes, with `-m <parent-number>` to specify the mainline                                                                     |
| What's the underlying principle?    | Cherry-pick is commit-level; merge/rebase are branch-level. Use the smallest tool that solves the problem                  |
