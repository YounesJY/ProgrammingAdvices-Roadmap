# Branch Lifecycle & Safe Branch Hygiene

## 1. The Question

Two separate questions, often confused:

1. Should I delete my local `main` branch to prevent accidental commits or pushes?
2. Should I delete `JY/feature-login` after the PR is merged?

They have **opposite answers**, and the reason is the same: **<mark>a branch is <u>only worth keeping</u> while it <u>has a job</u></mark>**.

---

## 2. Deleting Local `main` — No

**Verdict: <mark><u>not recommended</u></mark>.**

### 2.1 Why it seems appealing

The fear is real: you're on `main`, you edit something, you commit, you push. Bad.

But the branch isn't the cause. **<mark>The cause is <u>operating without checking which branch you're on</u></mark>.** Deleting `main` removes the branch, not the habit — and the habit is what protects you on every other branch too.

### 2.2 What it actually breaks

| Problem                        | Detail                                                                                                                                 |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| Synchronization becomes manual | `git switch main && git pull` is the standard update path. Without a local `main`, you must fetch and merge/update by hand every time. |
| Detached or ad-hoc refs        | You end up tracking `origin/main` directly, which is read-only-by-convention and easy to misuse.                                       |
| No working copy of the trunk   | You cannot inspect, test, or branch from the latest trunk locally without extra steps.                                                 |
| Doesn't scale                  | The same "delete the risky branch" logic would delete every branch you're afraid of. That's not a workflow.                            |

### 2.3 The actual protections

| Protection               | How                                                                                                                                                                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Check before you act     | `git branch --show-current` before commit/push. Cheap, reliable.                                                                                                                                     |
| Remote branch protection | GitHub branch protection on `main`: no direct pushes, require PR, require review. Enforced server-side — cannot be bypassed locally.                                                                 |
| Use `git switch`         | `git switch main` / `git switch -c feature/x` makes branch intent explicit. `git checkout` overloads branch switching with file restoration — a classic source of "I committed to the wrong branch." |
| Read the prompt          | A shell prompt showing the current branch (`__git_ps1`, Starship, oh-my-posh) makes the wrong-branch state visible at all times.                                                                     |

### 2.4 If you insist on no local `main`

There is a legitimate workaround, **<mark>not a fix</mark>**:

```bash
git fetch origin main:main   # updates local main without checking it out
```

This works while you're on another branch. It is a **<mark><u>workaround</u></mark>**, **<mark><u>not</u> standard practice</mark>**. The standard practice is: keep `main`, protect it remotely, check your branch locally.

---

## 3. Deleting `JY/feature-login` After Merge — Yes

**Verdict: <mark>delete it, <u>local and remote</u></mark>.**

### 3.1 Why

| Reason                             | Detail                                                                                                                                                |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| The branch's job is done           | It existed to carry one change from idea to `main`. The merge completed that.                                                                         |
| Stale branches cause confusion     | Old branches pile up in `git branch`, in the remote, in PR dropdowns, in IDE branch pickers.                                                          |
| Divergence risk                    | If you keep pushing to a merged branch, its history diverges from `main`. Re-merging it produces conflicts and duplicate commits.                     |
| Squash/rebase merges make it worse | After a squash merge, the branch's commits are *not* in `main`'s history — continuing to use the branch creates two divergent lines of the same work. |

### 3.2 Safe deletion

| Command                                     | Behavior                                                                                                                        |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `git branch -d JY/feature-login`            | Deletes only if merged into the current branch (or its upstream). **<mark>Refuses otherwise.</mark>** This is the safe default. |
| `git branch -D JY/feature-login`            | Force delete, ignores merge status. Use only when you know the work is preserved elsewhere (e.g., squash-merged).               |
| `git push origin --delete JY/feature-login` | Deletes the remote branch.                                                                                                      |

**<mark>The `-d` refusal is<u> a feature</u></mark>**: it catches "I thought this was merged" **<mark><u>before you lose commits</u></mark>**.

### 3.3 After a squash merge

`git branch -d` will refuse, because the branch's commits aren't literally in `main`'s history — the squash created a new commit. If you've verified the PR is merged and the content is in `main`, `git branch -D` is correct here.

---

## 4. The Full Post-Merge Sequence

```bash
# 1. Return to trunk
git switch main

# 2. Get the merged PR and everyone else's updates
git pull origin main

# 3. Delete the local feature branch
git branch -d JY/feature-login        # -D if squash-merged and verified

# 4. Delete the remote feature branch
git push origin --delete JY/feature-login

# 5. Prune stale remote-tracking refs
git fetch -p
```

Step 5 matters: `git fetch -p` removes local `origin/JY/feature-login` tracking refs for branches deleted on the remote. Without it, `git branch -a` **<mark>keeps showing <u>ghosts</u></mark>**.

---

## 5. The Underlying Principle

| Branch type               | Lifetime   | Rule                                                                                |
| ------------------------- | ---------- | ----------------------------------------------------------------------------------- |
| Trunk (`main`, `develop`) | Permanent  | **<mark><u>Keep</u> locally, <u>protect</u> remotely</mark>**                       |
| Feature / topic branches  | One change | **<mark><u>Create per task</u></mark>**, **<mark><u>delete after merge</u></mark>** |
| Hotfix branches           | One fix    | Same as feature                                                                     |

A branch is a **<mark>pointer to a line of work</mark>**. When the work is in the trunk, the pointer is dead weight. When the work is the trunk, the pointer is the trunk — don't delete it.

---

📌 **Summary**

| Question                                  | Answer                                                                                     |
| ----------------------------------------- | ------------------------------------------------------------------------------------------ |
| Delete local `main` to prevent accidents? | No. Breaks sync, doesn't fix the root cause                                                |
| What actually prevents accidents?         | `git branch --show-current`, `git switch`, remote branch protection, prompt showing branch |
| Delete `JY/feature-login` after PR merge? | Yes — local and remote                                                                     |
| Safe local delete command?                | `git branch -d` (refuses if unmerged)                                                      |
| After a squash merge?                     | `git branch -D` once you've verified the content is in `main`                              |
| Delete remote branch?                     | `git push origin --delete <branch>`                                                        |
| Clean up tracking refs?                   | `git fetch -p`                                                                             |
| Core rule                                 | Trunk branches are permanent; feature branches die at merge                                |
