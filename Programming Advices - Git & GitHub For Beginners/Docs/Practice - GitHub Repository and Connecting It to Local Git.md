# Practice: GitHub Repository and Connecting It to Local Git

## 1. Introduction

In the previous lessons, we learned that Git works locally and GitHub stores repositories online. Now we are ready for the first real GitHub workflow: taking a project from your computer and connecting it to GitHub.

Before this lesson, your commits exist only on your computer.
After this lesson, your commits can exist on GitHub too.

---

## 2. The Concept

To put a local Git project on GitHub, you need two things:

1. A local Git repository on your computer.
2. A remote GitHub repository online.

Then you connect them:

```bash
git remote add origin <repository-url>
```

And send your commits:

```bash
git push -u origin main
```

The full idea:

1. Create project locally.
2. Initialize Git.
3. Commit your files.
4. Create an empty repository on GitHub.
5. Connect local to remote.
6. Push your commits.

---

## 3. Demo — Push a Local Project to GitHub

Imagine a folder called `calculator-app`:

```text
calculator-app
├── main.cpp
└── README.md
```

### Step 1 — Open the Project Folder

```bash
cd calculator-app
```

### Step 2 — Initialize Git

```bash
git init
git status
```

### Step 3 — Stage the Files

```bash
git add .
```

*(Remember: `git add` does not upload files to GitHub. It only moves changes to the staging area.)*

### Step 4 — Create the First Commit

```bash
git commit -m "Initial commit"
```

The project is saved locally, but not yet on GitHub.

### Step 5 — Create an Empty Repository on GitHub

Go to GitHub and create a new repository (e.g., `calculator-app`).

**Important:** Because your local project already has files, create the GitHub repository **empty**. Do not check "Add a README file", `.gitignore`, or `license`. 

**Why?** If GitHub creates files online while your local repo also has files, you will need to pull and merge before pushing. Starting empty avoids that headache.

### Step 6 — Connect Local Git to GitHub

```bash
git remote add origin https://github.com/username/calculator-app.git
```

This **<mark>tells Git</mark>**: *"Add a remote repository, call it `origin`, and use this URL."*

### Step 7 — Check the Remote Connection

```bash
git remote -v
```

```text
origin  https://github.com/username/calculator-app.git (fetch)
origin  https://github.com/username/calculator-app.git (push)
```

`origin` is **<mark><u>the nickname</u></mark>** for the GitHub repo.

### Step 8 — Make Sure the Branch is Called `main`

```bash
git branch -M main
```

Modern GitHub **<mark><u>expects</u> the default branch</mark>** to be `main`. This **<mark>forces your current branch</mark>** to be named `main`.

### Step 9 — Push to GitHub

```bash
git push -u origin main
```

- `push` sends your commits.
- `-u` sets `origin/main` as **<mark>the default <u>upstream</u></mark>**, so future pushes can just be `git push`.

Refresh GitHub, and your files are online.

---

## 4. Understanding `-u`

The `-u` flag means **<mark>set upstream</mark>**. It **<mark>tells Git</mark>**: *"From now on, my local `main` branch **<mark>is connected to</mark>** `origin/main`."*

- First push: `git push -u origin main`
- Future pushes: `git push`

---

## 5. Full Command Flow

```bash
cd calculator-app
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/username/calculator-app.git
git branch -M main
git push -u origin main
```

---

## 6. Common Mistakes

### Mistake 1 — Creating the GitHub repo with a README

If you create the GitHub repo with a README, and your local repo has commits, Git will reject your push:

```text
rejected
failed to push some refs
```

**<mark>Solution</mark>:** Create the GitHub repo **<mark><u>empty</u></mark>**. 

*⚠️ Course Omission:* The course doesn't tell you how to fix this if you already made the mistake. If you did, you can force-push over it (`git push -u origin main --force`) **<mark>only if you are <u>absolutely sure no one else is working on that remote repo</u> and you want to permanently overwrite the GitHub README</mark>**. Otherwise, you must `git pull origin main --allow-unrelated-histories` to merge them.

### Mistake 2 — Thinking `git remote add` uploads the project

`git remote add` **<mark>only creates <u>the connection</u></mark>**. It does not send files. You must run `git push` to send commits.

---

## 7. Wrap-up

To upload a local project to GitHub, you need three main actions:

1. Commit your work locally.
2. Connect the local repository to GitHub (`git remote add`).
3. Push the commits to GitHub (`git push`).

> **`remote add` = connect. `push` = upload commits.**

Next: Cloning a repository.

---

📌 **Summary**

| Question                            | Answer                                                          |
|:----------------------------------- |:--------------------------------------------------------------- |
| How to connect local to remote?     | `git remote add origin <url>`                                   |
| How to check the connection?        | `git remote -v`                                                 |
| How to set the branch to `main`?    | `git branch -M main`                                            |
| How to push for the first time?     | `git push -u origin main`                                       |
| What does `-u` do?                  | Sets the upstream, allowing future `git push` without arguments |
| Should the GitHub repo be empty?    | Yes, if your local repo already has commits                     |
| Does `git remote add` upload files? | No. It only connects. You must `git push`.                      |
