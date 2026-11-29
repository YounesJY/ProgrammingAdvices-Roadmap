# Git Flow: Team Contribution Guide

> **<mark>Golden rule:</mark>** **<mark><u>nobody touches</u> `main` <u>directly</u></mark>**. Local `main` **<mark><u>stays</u></mark>** on every machine; `origin/main` is **<mark><u>protected server-side</u></mark>**. Work only on `feature/*` branches, merge into `develop` through a Pull Request, and `develop` goes to `main` only after a team meeting where all 4 of us approve it.

```
main     o-----------------------------------------o  v1.0.0
         |                                         ^
         |                              meeting: all 4 approve
develop  -----o---------------o----------------o---+
               \             /   PR + 1 review
feature/*       o---o---o---+
                feat commits
```

---

## 1. Branches

| Branch                 | Purpose                                                             | Created from  | Merged into            |
| ---------------------- | ------------------------------------------------------------------- | ------------- | ---------------------- |
| `main`                 | Stable, production-ready code. Protected: no direct push.           | -             | -                      |
| `develop`              | Integration branch. All finished work lands here.                   | `main`        | `main` (after meeting) |
| `feature/feature-name` | One branch per feature. Example: `feature/user-authentication`      | `develop`     | `develop`              |
| `fix/bug-name`         | Bug fix found during development. Example: `fix/login-null-error`   | `develop`     | `develop`              |
| `hotfix/name`          | Urgent fix for a bug in production. Example: `hotfix/payment-crash` | `origin/main` | `main` and `develop`   |

---

## 2. Rules for main

- No direct push to `main`, **<mark><u>ever</u></mark>**. Enforced by GitHub branch protection on `origin/main` — not by deleting anything locally.
- **<mark><u>Keep</u> your local `main` branch.</mark>** It exists to inspect the trunk, tag releases, and pull updates cleanly. Deleting it does not stop accidental pushes (you can still `git push origin HEAD:main` from any branch) — **<mark><u>server-side protection</u> does</mark>**.
- The only branch allowed to merge into `main` is `develop` (plus an approved `hotfix/*`).
- `develop` is merged into `main` only after a team meeting where **<mark>all 4 members <u>review and approve</u></mark>** it.
- The merge is done with a Pull Request `develop` → `main` on the remote, then the release is tagged, for example `v1.0.0`.

**Protect `origin/main` (once, on GitHub)**

Settings → Branches → Add branch protection rule for `main`:

- Require a pull request before merging
- Require approvals (set to 4, or your team size)
- Do not allow bypassing the above settings

**<mark><u>Check</u> your current branch <u>before</u> committing or pushing</mark>**

```bash
git branch --show-current
```

This is the habit that actually prevents wrong-branch commits. Deleting a branch does not replace it.

**Tag the release after the merge**

```bash
git fetch origin
git tag -a v1.0.0 origin/main -m "Release v1.0.0"
git push origin v1.0.0
```

---

## 3. Daily workflow

**1. Update develop**

```bash
git switch develop
git pull origin develop
```

**2. Create your branch**

```bash
git switch -c feature/feature-name
```

**3. Code and commit** (see the commit convention)

```bash
git add .
git commit -m "feat(frontend): add login form"
```

**4. Push your branch**

```bash
git push origin feature/feature-name
```

**5. Open a Pull Request to `develop`**

At least 1 other member must review it.

**6. <mark>After approval</mark>: merge into `develop`, <mark><u>delete the branch</u></mark>**

```bash
git switch develop
git pull origin develop
git branch -d feature/feature-name
git push origin --delete feature/feature-name
git fetch -p
```

---

## 4. Commit convention

**Format:** `type(scope): description`

| Type       | Use it for                             |
| ---------- | -------------------------------------- |
| `feat`     | A new feature                          |
| `fix`      | A bug fix                              |
| `docs`     | Documentation only                     |
| `style`    | Formatting, no logic change            |
| `refactor` | Code restructuring, no behavior change |
| `test`     | Adding or fixing tests                 |
| `perf`     | Performance improvement                |
| `ci`       | CI/CD pipeline changes                 |
| `build`    | Build system or dependencies           |
| `chore`    | Maintenance tasks, config, tooling     |

**Scopes:** `frontend`, `backend`, `database`, `devops`, and any project-specific scope the team agrees on.

**Examples**

```
feat(frontend): add login form
fix(backend): handle null user in auth service
refactor(database): rename users table columns
ci(devops): add GitHub Actions build step
docs: update README setup steps
```

- **<mark>Use <u>the imperative mood</u>: "add", not "added" or "adding"</mark>**.
- **<mark>Keep the first line <u>under about</u> 70 characters</mark>**.
- **<mark>One commit = <u>one logical change</u></mark>**.

---

## 5. Why the rules exist

**<mark>Each rule protects <u>a specific property</u></mark>**. Understanding the property is what lets you apply the rule to situations the guide doesn't cover.

| Rule                                             | Why it exists                                                                                                                                                                         | What it protects                                                                |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| No direct push to `main` or `develop`            | **<mark>Both are <u>integration points</u></mark>**; a direct push bypasses review and the agreed ordering (features → `develop`, releases → `main`).                                 | The review gate and the audit trail of what entered the trunk, and when.        |
| No merge into `main` without the meeting         | **<mark>`main` is <u>the release line</u></mark>**. A merge into it is a statement that the code is production-ready, and all four members agree.                                     | The meaning of `main` and of a version tag.                                     |
| Keep local `main`; protect `origin/main`         | **<mark>Server-side protection <u>cannot be bypassed</u> locally</mark>**; deleting a local branch can be. The branch is not the risk — **<mark><u>the missing check</u> is</mark>**. | Actual protection against accidental pushes, without breaking sync and tagging. |
| One feature per branch                           | **<mark>A branch is <u>a unit of review and revert</u></mark>**. Mixed features cannot be approved or reverted independently.                                                         | Independent merge, review, and revert for each change.                          |
| Don't reuse a merged branch                      | After merge, its commits are in the trunk. Continuing to use it **<mark><u>diverges</u> from the trunk</mark>** and re-merges duplicates.                                             | One-to-one mapping between branch and merge event.                              |
| No vague commit messages                         | History is read by future-you and by tooling (`git log`, `git blame`, bisect, release notes). **<mark>Vague messages <u>force opening</u> diffs</mark>**.                             | The history's usefulness as a record.                                           |
| Resolve conflicts on your own branch             | `develop` must always be in a mergeable, buildable state. A broken state on `develop` is inherited by everyone who pulls it.                                                          | `develop`'s mergeability and buildability at all times.                         |
| Pull `develop` before branching                  | **<mark>Branching from <u>stale</u> `develop` creates conflict</mark>** debt from day one and grows it for the branch's whole life.                                                   | Short-lived branches with small conflict surfaces.                              |
| `hotfix/*` merges to both `main` and `develop`   | A fix that reaches `main` but not `develop` is reintroduced by the next release from `develop`.                                                                                       | The fix exists in every line that will ship.                                    |
| 1 reviewer for `develop`, 4 approvals for `main` | **<mark>Review cost <u>scales</u> with blast radius</mark>**. A bad `develop` merge is caught later; a bad `main` merge is shipped.                                                   | Cheap integration, expensive release.                                           |
| Delete feature branches after merge              | **<mark><u>The branch's job</u> ends at merge</mark>**. Stale branches clutter the branch list and invite reuse.                                                                      | A clean, readable branch list.                                                  |

---

## 6. Do and Don't

| DO                                                   | DON'T                                                                  |
| ---------------------------------------------------- | ---------------------------------------------------------------------- |
| Pull `develop` before creating a branch              | Push to `main` or `develop` directly                                   |
| Check `git branch --show-current` before commit/push | Assume you're on the right branch                                      |
| Keep local `main`; protect `origin/main`             | Delete local `main` — it doesn't prevent pushes and breaks sync        |
| Make small, focused commits                          | Merge anything into `main` without the team meeting                    |
| Resolve conflicts on your own branch                 | Write vague messages like "update" or "fix stuff"                      |
| Name branches clearly: `feature/feature-name`        | Work on several features in one branch                                 |
| Ask for a review before merging                      | Reuse a branch after it was merged                                     |
| Delete feature branches (local + remote) after merge | Leave merged branches lying around                                     |
| Use `git switch` for branch changes                  | Use `git checkout` for branch switching (overloaded with file restore) |
| Commit `.gitignore` before the first commit          | Commit build artifacts (`.vs/`, `bin/`, `obj/`, `node_modules/`)       |

---

> **<mark><u>Personal Conclusion</u></mark>**: Git is a local tool. You work on the project, keep `main` stable, and do new work on branches. When you're sure your branch is good, you merge it into `main` — the merge happens on your machine. **<mark><u>In a team</u></mark>**, you don't merge into `develop`/`main` yourself: the branch is pushed to GitHub so others can see it, and the merge is proposed as a Pull Request. **<mark>The PR is <u>the team-level equivalent</u> of `git merge`</mark>** — the merge still happens (server-side, on GitHub), but only after review and approval. The PR wraps the merge in a review gate that solo work doesn't need.

---

## 7. Quick cheat sheet

```bash
# start a feature
git switch develop && git pull origin develop
git switch -c feature/feature-name

# save work
git add .
git commit -m "feat(frontend): add login form"
git push origin feature/feature-name

# stay up to date with develop
git fetch origin
git merge origin/develop

# finish
# Open PR -> develop, get 1 review, merge, then:
git switch develop && git pull origin develop
git branch -d feature/feature-name
git push origin --delete feature/feature-name
git fetch -p

# one-time setup: protect origin/main on GitHub (Settings -> Branches)
# keep local main; check current branch before every commit/push
git branch --show-current

# release (only after meeting, all 4 approve)
# PR develop -> main on the remote, merge it, then:
git fetch origin
git tag -a vX.Y.Z origin/main -m "Release vX.Y.Z"
git push origin vX.Y.Z
```

> **Release checklist:** meeting held, all 4 members reviewed `develop`, all 4 approved, then merge the PR into `main` and tag the version.

---

## 8. Conflict resolution procedure

When `develop` has moved ahead and your branch conflicts:

```bash
# 1. Update your view of the remote
git fetch origin

# 2. Merge develop into your branch (do NOT rebase a pushed branch)
git switch feature/feature-name
git merge origin/develop

# 3. Resolve conflicts in your editor
#    Edit the conflicted files, remove <<<<<<< ======= >>>>>>> markers

# 4. Stage and commit the resolution
git add <resolved-files>
git commit

# 5. Push the resolution
git push origin feature/feature-name
```

**<mark>Why merge, <u>not rebase</u>:</mark>** your branch is already pushed and possibly under review. Rebasing rewrites its commits, **<mark>which <u>forces a force-push</u> and breaks the reviewer's view of the diff</mark>**. **<mark>Rebase <u>only</u> un-pushed, unreviewed work</mark>**; **<mark>merge <u>anything shared</u></mark>**.

---

## 9. Stale branch policy

**<mark>A branch untouched for two weeks is <u>decaying</u></mark>**. Before opening or updating its PR:

```bash
git fetch origin
git switch feature/feature-name
git merge origin/develop
```

If the conflicts are large and the work is no longer needed, close the PR and delete the branch. A branch that can't be merged cheaply has negative value.

---

## 10. Force-push policy

- **Never** force-push `main` or `develop`.
- **Never** force-push a branch someone is reviewing without telling them.
- On your own un-reviewed branch, prefer `git push --force-with-lease` over `--force`. It refuses if the remote has moved since your last fetch, which catches the "someone else pushed to my branch" case.

---

📌 **Summary**

| Question                 | Answer                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| What is this guide?      | A Git Flow contribution guide for a 4-person team with a release-approval gate                                                 |
| Branch model?            | `main` (protected) ← `develop` ← `feature/*`; `hotfix/*` from `origin/main` to both `main` and `develop`                       |
| Local `main`?            | Keep it. Protect `origin/main` server-side instead of deleting the local branch                                                |
| Commit format?           | `type(scope): description`, imperative mood, <70 chars, one logical change                                                     |
| Review gates?            | 1 reviewer for `develop`, all 4 approvals + meeting for `main`                                                                 |
| Conflict resolution?     | Merge `origin/develop` into your branch; never rebase a pushed branch                                                          |
| After merge?             | Delete the feature branch (local + remote) and `git fetch -p`                                                                  |
| Force-push?              | Never on `main`/`develop`; on your own branch use `--force-with-lease`                                                         |
| Why do the Don'ts exist? | Each protects a specific property: review gate, release meaning, mergeability, revert independence, history usability — see §5 |