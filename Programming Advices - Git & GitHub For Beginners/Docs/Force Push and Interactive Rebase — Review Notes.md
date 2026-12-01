# Force Push & Interactive Rebase — Review Notes

## 1. The Connection

**Yes, the lesson is directly about rebase.** The second half of the lesson — removing a commit from the middle with `git rebase -i HEAD~N` — is an interactive rebase operation. Force push is the *delivery mechanism* for the rewritten history that rebase produces.

The relationship in one sentence: **rebase rewrites local history; force push replaces remote history with the rewritten version.**

| Operation                     | What it changes                                        | Where      |
| ----------------------------- | ------------------------------------------------------ | ---------- |
| `git rebase -i`               | Rewrites local commits (drop, reorder, squash, reword) | Local only |
| `git push --force-with-lease` | Replaces the remote branch with your local branch      | Remote     |

Without the rebase, there is nothing to force-push. Without the force push, the rebase stays local and the remote still has the old history.

---

## 2. Force Push — Two Forms

### 2.1 `--force`

```bash
git push --force
```

Means: *replace the remote branch with my local branch, unconditionally.*

```
Remote:  A ── B ── C
Local:   A ── B
Result:  A ── B          (C is gone from the remote)
```

**The risk:** if someone else pushed to the branch after your last fetch, `--force` silently overwrites their commits. Their work disappears from the remote.

### 2.2 `--force-with-lease`

```bash
git push --force-with-lease
```

Means: *replace the remote branch only if the remote is still where I last saw it.*

It records the remote-tracking ref (`origin/branch`) at the time of your last fetch. If the actual remote has moved since then, the push is **rejected**. Someone else's commits are protected.

**Prefer `--force-with-lease` in every case where `--force` would be used.**

---

## 3. The Critical Note: Fetch Before Force-Push

This is the most important operational point, and it is easy to get wrong.

### 3.1 What `--force-with-lease` actually checks

`--force-with-lease` compares the remote's current state against **your local remote-tracking ref** (`origin/branch`) — not against the real remote.

That ref is only updated by `git fetch` (or `git pull`, which fetches first).

### 3.2 The trap

If you run `--force-with-lease` **without fetching first**, your `origin/branch` ref is stale. Git compares the remote against a stale expectation:

| Timeline                     | State of `origin/branch` | Remote actual             |
| ---------------------------- | ------------------------ | ------------------------- |
| You last fetched             | B                        | B                         |
| Colleague pushes C           | B (unchanged locally)    | B ── C                    |
| You run `--force-with-lease` | Expects B                | Sees C ≠ B → **rejects**? |

In the simple case, it rejects — which is the safety working correctly.

**But** if your stale ref happens to match what the remote *was* when someone else pushed, or if your local branch was rebased in a way that makes the lease compare equal, the push can go through and delete their commits. The lease is a *heuristic*, not a guarantee — it only protects against changes since your last fetch.

### 3.3 The rule

> **Always `git fetch` (or `git pull`) immediately before `git push --force-with-lease`.**

```bash
git fetch origin
git push --force-with-lease
```

This updates `origin/branch` to the true remote state. Now the lease check is meaningful: it compares against reality, not against memory. If the fetch reveals new commits, you see them *before* the force push, and you can decide whether to rebase on top of them instead of overwriting them.

### 3.4 The sequence that is actually safe

```bash
# 1. See what's really on the remote
git fetch origin

# 2. Inspect: did anyone push since my last fetch?
git log --oneline origin/<branch> -5

# 3. If the remote moved, rebase your work onto it instead of overwriting
git rebase origin/<branch>

# 4. If the remote is unchanged, force-push with lease
git push --force-with-lease
```

Step 2 is the decision point. If `origin/<branch>` contains commits you don't have, **do not force-push** — integrate them first. Force-push is for replacing *your own* unshared history, not for erasing colleagues' work.

---

## 4. Removing a Commit from the Middle

The lesson's second half is an interactive rebase. The mechanics:

### 4.1 The situation

```
A ── B ── C ── D
        ↑
      remove
```

Want: `A ── B ── D'` (C removed, D preserved with a new hash because its parent changed).

### 4.2 The procedure

```bash
git log --oneline
# pick the commit count: B, C, D = 3 commits back
git rebase -i HEAD~3
```

The editor opens with:

```
pick 111111 B
pick 222222 C
pick 333333 D
```

Change `pick` to `drop` on the line for C:

```
pick 111111 B
drop 222222 C
pick 333333 D
```

Save and close. Git rewrites:

```
A ── B ── D'
```

`D` becomes `D'` — different hash, same content, because its parent changed from `C` to `B`.

### 4.3 Update the remote

```bash
git fetch origin
git push --force-with-lease
```

The fetch first, per §3.

### 4.4 Why D changes hash

A commit's hash is computed from its content **and its parent's hash**. Changing the parent from `C` to `B` changes D's hash. This is not a side effect — it is the definition of a commit. Every commit after the removed one gets a new hash.

---

## 5. Removing the Latest Commit

The lesson's quick recipe:

```bash
git reset --hard HEAD~1
git push --force-with-lease
```

| Command                       | Effect                                                                |
| ----------------------------- | --------------------------------------------------------------------- |
| `git reset --hard HEAD~1`     | Moves `HEAD` back one commit; discards working tree and index changes |
| `git push --force-with-lease` | Replaces the remote branch                                            |

**`--hard` is destructive locally** — uncommitted changes are lost. Use `--soft` (keep changes staged) or `--mixed` (keep changes unstaged) if you want to preserve the work.

And again: `git fetch` before the force push.

---

## 6. Safety Rules

| Rule                                                             | Why                                                                                         |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Never `--force`; always `--force-with-lease`                     | The lease catches the "someone else pushed" case                                            |
| Always `git fetch` before `--force-with-lease`                   | The lease compares against your local tracking ref; a stale ref makes the check meaningless |
| Never force-push `main` or `develop`                             | Shared trunks; rewriting them breaks everyone's history                                     |
| Never force-push a branch someone is reviewing                   | Their diff view breaks; coordinate first                                                    |
| Force-push only your own unshared work                           | The purpose is replacing history nobody else depends on                                     |
| Inspect `origin/<branch>` before deciding                        | If the remote moved, rebase onto it instead of overwriting                                  |
| Prefer `--force-with-lease` over `--force` even on solo branches | Costs nothing, catches mistakes                                                             |

---

## 7. How the Pieces Fit

| Step | Command                             | Purpose                                                    |
| ---- | ----------------------------------- | ---------------------------------------------------------- |
| 1    | `git fetch origin`                  | Update local view of the remote; make the lease meaningful |
| 2    | `git log --oneline origin/<branch>` | Check whether the remote moved                             |
| 3    | `git rebase -i HEAD~N`              | Rewrite local history (drop, reorder, squash, reword)      |
| 4    | `git log --oneline`                 | Verify the rewritten history is what you intend            |
| 5    | `git push --force-with-lease`       | Replace the remote with the rewritten branch               |

The rebase is the *change*; the force push is the *publication*; the fetch is the *safety check*.

---

📌 **Summary**

| Question                                         | Answer                                                                                                       |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Is force push related to rebase?                 | Yes — rebase rewrites local history; force push publishes it by replacing the remote                         |
| `--force` vs `--force-with-lease`?               | `--force` overwrites unconditionally; `--force-with-lease` refuses if the remote moved since your last fetch |
| Must you fetch before `--force-with-lease`?      | **Yes.** The lease compares against your local tracking ref; a stale ref makes the check unreliable          |
| What does `--force-with-lease` actually protect? | Changes pushed to the remote since your last fetch — not arbitrary concurrent work                           |
| How to remove a middle commit?                   | `git rebase -i HEAD~N`, change `pick` to `drop`, save, then `git fetch` + `git push --force-with-lease`      |
| Why does the next commit's hash change?          | A commit hash includes its parent's hash; changing the parent changes the hash                               |
| How to remove the latest commit?                 | `git reset --hard HEAD~1` then `git fetch` + `git push --force-with-lease`                                   |
| When is force push acceptable?                   | Only on your own unshared branch, after fetching and verifying the remote hasn't moved                       |
| When is it never acceptable?                     | On `main`/`develop`, on a branch under review, or without fetching first                                     |
