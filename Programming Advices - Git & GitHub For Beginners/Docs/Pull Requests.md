# Pull Requests

## 1. Introduction

In real projects, developers **<mark><u>do not</u> put changes <u>directly</u> into <u>the main branch</u></mark>**. Why? Because the main branch **<mark><u>should stay stable</u></mark>**.

If every developer pushes directly to `main`:

- A developer may break a feature.
- Another may delete something by accident.
- A bug may be added without anyone noticing.

This is why teams use **<mark>Pull Requests (<u>PRs</u>)</mark>**.

A Pull Request allows developers to **<mark>review changes <u>before</u> merging them</mark>** into the main branch.

---

## 2. The Concept

A Pull Request is a **<mark>GitHub feature</mark>** used to **<mark><u>review</u> and <u>merge changes</u></mark>**. 

It usually means:

> *"I made changes in a branch. Please review them. If everything is okay, merge them into the main branch."*

**<mark><u>Critical Distinction</u>:</mark>**

| Command / Feature | What it is                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| **`git pull`**    | **<mark>A <u>Git command</u></mark>** on your computer (**<mark>Remote → Local</mark>**).        |
| **Pull Request**  | **<mark>A <u>GitHub review process</u></mark>** (**<mark>Feature Branch → Main Branch</mark>**). |

The names sound similar, but they are completely different things.

---

## 3. Mental Model

Think of your `main` branch like the official classroom notebook. Everyone depends on it. You do not want anyone writing directly inside it without checking.

So instead:

- Each student writes changes on a **draft paper** (feature branch).
- They show the paper to the teacher (Pull Request).
- If approved, the paper is added to the official notebook (Merge).

| Concept        | Analogy                                    |
|:-------------- |:------------------------------------------ |
| `main` branch  | Official notebook.                         |
| Feature branch | Draft paper.                               |
| Pull Request   | "Please review my draft before adding it." |

---

## 4. The Basic PR Workflow

1. Start from `main`.
2. Create a new branch.
3. Make changes.
4. Commit the changes.
5. Push the branch to GitHub.
6. Open a Pull Request.
7. Review the changes.
8. Merge the Pull Request.

---

## 5. Demo — Create a Pull Request

### Step 1 — Start from `main`

```bash
git switch main
git pull
git status
```

This ensures your local `main` **<mark>has <u>the latest version</u> from GitHub</mark>**.

### Step 2 — Create a New Branch

```bash
git switch -c feature-multiplication
```

### Step 3 — Make the Change

Add a multiplication function to `calculator.cpp`:

```cpp
int multiply(int a, int b)
{
    return a * b;
}
```

### Step 4 — Stage and Commit

```bash
git add calculator.cpp
git commit -m "Add multiplication function"
```

GitHub does not know about this branch yet.

### Step 5 — Push the Branch to GitHub

```bash
git push -u origin feature-multiplication
```

Now GitHub can see your branch and your commit.

### Step 6 — Open the Pull Request

On GitHub, click **"Compare & pull request"**. 

The PR compares:

- **base branch:** `main`
- **compare branch:** `feature-multiplication`

Meaning: *"I want to merge `feature-multiplication` into `main`."*

### Step 7 & 8 — Title and Description

**Bad title:** `Update`
**Better title:** `Add multiplication function`

A helpful description explains *what* changed and *why*:

> *This PR adds a multiplication function to calculator.cpp. Reason: The calculator currently supports basic operations, and multiplication is needed for the next feature.*

### Step 9 — Review the Changes

GitHub shows the diff:

- Which files changed.
- Which lines were added/removed.
- The reviewer can approve or request changes.

### Step 10 — Merge the Pull Request

If everything looks good, merge it. 

> **<mark>What actually happens when you click "<u>Merge</u>" on GitHub?</mark>**
> GitHub performs a `git merge` on the server. **<mark>Depending on <u>the repo settings</u></mark>**, this will either be a **<mark>Fast-Forward merge</mark>** (if `main` hasn't changed) or a **<mark>Merge Commit</mark>** (if `main` has diverged). This is exactly the same mechanic as running `git merge` locally, but executed on GitHub's servers.

---

## 6. PR vs Merge vs `git pull`

| Action           | What it does                               | Where it happens     |
|:---------------- |:------------------------------------------ |:-------------------- |
| **`git pull`**   | Downloads remote changes to your computer. | Local Terminal.      |
| **Pull Request** | Requests a review of a branch.             | GitHub.              |
| **Merge**        | Combines the branch into `main`.           | GitHub (or locally). |

> **<mark>Opening a Pull Request <u>does not immediately</u> change the main branch.</mark>** It is a *request*. The merge happens after approval.

---

## 7. Why Pull Requests Are Useful

- **Code Review:** Catch mistakes before merging.
- **Discussion:** Comment on specific lines.
- **Safety:** **<mark>Keep `main` <u>stable</u></mark>**.
- **Tracking:** Connect code changes to issues/tasks.
- **History:** Document *why* a change was made.

---

## 8. Example Team Workflow

Three developers working on the same project:

- Developer A: `feature-login`
- Developer B: `feature-payment`
- Developer C: `feature-profile`

**<mark><u>Each</u> pushes <u>their branch</u> and <u>opens a PR</u></mark>**. The team reviews them one by one. Only approved changes merge into `main`.

---

## 9. Common Mistakes

### Mistake 1 — Reversing the Direction

Setting `base: feature-multiplication` and `compare: main` is backwards.
**Correct:** `base: main`, `compare: feature-multiplication`.

### Mistake 2 — Thinking a PR replaces commits

A PR is built *from* commits. **<mark><u>Without commits</u> on the branch, <u>there is nothing to review</u></mark>**.
**Flow:** Make changes → Commit → Push branch → Open PR.

### Mistake 3 — Dumping random changes

Do not combine "Fix login," "Change colors," and "Add payment" into one PR. **Small, focused PRs are easier to review and safer to merge.**

---

## 10. Wrap-up

A Pull Request is a request to review and merge changes.

> **Pull Requests protect the main branch.**

They make teamwork safer and help keep the project stable.

Next: GitHub Terminology (repo, fork, clone, PR) and a complete real-world practice.

---

📌 **Summary**

| Question                                    | Answer                                                                  |
|:------------------------------------------- |:----------------------------------------------------------------------- |
| What is a Pull Request?                     | A GitHub review process to merge a feature branch into `main`.          |
| Is a PR the same as `git pull`?             | No. `git pull` is a local command. A PR is a GitHub feature.            |
| What is the PR direction?                   | `base: main`, `compare: feature-branch`.                                |
| Does opening a PR merge the code?           | No. It requests a review. The merge happens after approval.             |
| What happens when you merge a PR on GitHub? | GitHub runs a `git merge` on the server (Fast-forward or Merge Commit). |
| Can you open a PR without commits?          | No. There is nothing to review.                                         |
| Why are small PRs better?                   | They are easier to review and safer to merge.                           |
| What is the golden rule?                    | Pull Requests protect the `main` branch.                                |
