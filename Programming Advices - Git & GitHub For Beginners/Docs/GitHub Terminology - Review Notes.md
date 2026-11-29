# GitHub Terminology — Review Notes

## 1. Terminology Map

| Term              | Meaning                                                                      | Direction / Scope          |
| ----------------- | ---------------------------------------------------------------------------- | -------------------------- |
| Repository        | Project container on GitHub: files, history, branches, issues, PRs, settings | GitHub                     |
| README            | Front page of the project, written in Markdown (`README.md`)                 | GitHub repo root           |
| Clone             | Download a repo to your computer                                             | GitHub → local             |
| Fork              | Copy someone else's repo into your GitHub account                            | Their GitHub → your GitHub |
| Issue             | Task, bug, question, or discussion inside a repo                             | GitHub                     |
| Collaborator      | Person granted permission to work on the repo                                | GitHub                     |
| Pull Request (PR) | Request to review and merge a branch's changes                               | GitHub                     |
| Branch            | Parallel line of work                                                        | Local and/or remote        |
| Main branch       | Stable trunk (`main`, historically `master`)                                 | Both                       |
| Remote            | Connection from local repo to an online repo                                 | Local → online             |
| Origin            | Default nickname for the remote                                              | Local                      |

---

## 2. The Two Confusions Worth Killing

### 2.1 Clone vs Fork

|             | Clone                                      | Fork                                      |
| ----------- | ------------------------------------------ | ----------------------------------------- |
| Action      | Download                                   | Copy                                      |
| From        | GitHub repo                                | Someone else's GitHub account             |
| To          | Your computer                              | Your GitHub account                       |
| Result      | Local working copy                         | Independent GitHub repo you own           |
| Typical use | Work on an existing project you can access | Contribute to a project you can't push to |

**<mark>A fork is <u>often followed</u> by a clone of your fork</mark>** — two steps, two different operations.

### 2.2 Pull Request vs `git pull`

|           | `git pull`                                             | Pull Request                                        |
| --------- | ------------------------------------------------------ | --------------------------------------------------- |
| Type      | Git command                                            | GitHub review process                               |
| Effect    | Fetches + merges remote changes into your local branch | Proposes merging a branch into another, with review |
| Location  | Your machine                                           | GitHub                                              |
| Direction | Remote → local                                         | Branch → branch (on GitHub)                         |

**<mark>The names collide; <u>the concepts don't</u></mark>**. `git pull` brings changes *down*. A PR asks to bring changes *in* — into `main`, after review.

---

## 3. Remote and Origin

```bash
git remote add origin https://github.com/username/calculator-app.git
```

- **Remote** — a named link from your local repo to an online repo.
- **Origin** — **<mark><u>the conventional name</u> for the primary remote</mark>**. **<mark>It is a *<u>nickname</u>*</mark>**, not a branch and not GitHub itself.

```bash
git remote -v
# origin  https://github.com/username/calculator-app.git (fetch)
# origin  https://github.com/username/calculator-app.git (push)
```

**<mark>A repo can have <u>multiple remotes</u></mark>** (e.g., `origin` = your fork, `upstream` = the original project). The name is arbitrary; `origin` is just the default.

---

## 4. Public vs Private Repository

|                     | Public                           | Private                           |
| ------------------- | -------------------------------- | --------------------------------- |
| Visible to          | Anyone                           | Only invited people               |
| Use cases           | Open source, portfolio, learning | Personal, company, client, school |
| Git/GitHub features | Identical                        | Identical                         |

Visibility changes who can *see* the repo. It changes nothing about how Git or GitHub work.

---

## 5. How the Terms Fit Together

A real workflow, using every term:

1. **Repository** exists on GitHub with a **README**.
2. You **clone** it (or **fork** then clone) to your machine.
3. A **collaborator** (or you) opens an **Issue** describing the work.
4. You create a **branch**, make changes, commit, push it to the **remote** (`origin`).
5. You open a **Pull Request** against **main**.
6. Review happens, the PR is merged, the **main branch** advances.

Each term names one moving part of that loop.

---

## 6. Practical Notes

- **<mark>`main` is <u>convention</u>, not a Git requirement.</mark>** `master` still exists in older repos. The course uses `main`.
- **<mark>Protected `main`</mark>** — many teams block direct pushes and require PRs. Enforced server-side on GitHub, not by your local habits.
- **<mark>A PR <u>is not required</u> by Git.</mark>** It is a GitHub (and GitLab/Bitbucket) feature layered on top of Git. Git itself only knows branches, commits, merges.
- **<mark>A remote branch and a local branch <u>are separate refs</u></mark>** that track each other. Pushing `feature-login` creates `origin/feature-login`; they can drift until you fetch/pull.

---

📌 **Summary**

| Question                    | Answer                                                                             |
| --------------------------- | ---------------------------------------------------------------------------------- |
| What is a repository?       | The project container on GitHub: files, history, branches, issues, PRs, settings   |
| Clone vs fork?              | Clone = GitHub → computer. Fork = their GitHub → your GitHub                       |
| Pull Request vs `git pull`? | PR = GitHub review-and-merge process. `git pull` = fetch + merge into local branch |
| What is a remote?           | A named connection from local repo to an online repo                               |
| What is `origin`?           | The default remote nickname — not a branch, not GitHub itself                      |
| Public vs private?          | Only visibility changes; Git and GitHub behavior is identical                      |
| What is a collaborator?     | A person granted permission to work on the repo                                    |
| What is an issue?           | A task, bug, question, or discussion inside a repo                                 |
