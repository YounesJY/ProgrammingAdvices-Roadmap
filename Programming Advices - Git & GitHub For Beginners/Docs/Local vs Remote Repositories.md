# Local vs Remote Repositories

## 1. Introduction

Git works on your computer. GitHub stores your Git project online.

Now we need to understand **<mark>one of <u>the most important ideas</u> in remote work</mark>**: **Local repository vs Remote repository**. Before you push, pull, clone, or fetch, **<mark>you <u>must understand where</u> the project exists</mark>**.

---

## 2. The Concept

A repository can exist in two main places:

| Type                  | Location                | Definition                          |
|:--------------------- |:----------------------- |:----------------------------------- |
| **Local repository**  | Your computer           | The copy you work on directly.      |
| **Remote repository** | Online (usually GitHub) | The online copy stored on a server. |

Both can contain the same project, commits, and branches. But they are in different places.

---

## 3. Mental Model

Think of your project like a notebook. 

- **Local repository** = the notebook on your desk. You can open it, write in it, and save changes.
- **Remote repository** = a copy of that notebook stored on a cloud shelf.

When you make **<mark>changes <u>on your computer</u></mark>**, the online copy **<mark><u>does not</u> update automatically</mark>**. You must send changes (`git push`).
When someone else **<mark>updates <u>the online copy</u></mark>**, your local copy **<mark><u>does not</u> update automatically</mark>**. You must bring changes (`git pull`).

---

## 4. The Local Repository

Created with `git init`. It contains a hidden `.git` folder.

All local commands work without the internet:

```bash
git status
git add .
git commit -m "Add first version"
git log --oneline
```

---

## 5. The Remote Repository

The online version, usually on GitHub.

It allows you to:

- Store the project online (backup).
- Share the project.
- Work with a team.
- Download on another computer.

Git does not connect to GitHub automatically. You must tell Git where the remote is.

### What is `origin`?

`origin` is not magic. It is just a **<mark><u>nickname</u></mark>** for the remote repository URL.

```bash
git remote add origin https://github.com/username/my-project.git
```

This means: *"Add a remote repository, call it `origin`, and use this URL."*

**<mark>To see <u>the connection</u></mark>**:

```bash
git remote -v
```

---

## 6. The Exact Mechanics: Push, Fetch, and Pull

The course provides a high-level summary, but **<mark>to avoid <u>illusions</u></mark>**, here is exactly what happens to your files and Git's internal database when you run these commands.

### The Key Concept: Remote-Tracking Branches

Git keeps a **<mark>local cache</mark>** of what the remote repository looks like. These are called **<mark><u>remote-tracking branches</u></mark>** (e.g., `origin/main`). 

**<mark>You <u>cannot edit</u> `origin/main` directly</mark>**. It is **<mark>a <u>read-only</u> snapshot</mark>** that Git updates when you communicate with the server. The comparison between your local `main` and `origin/main` is what tells you if you are ahead or behind.

> ### The Key Characteristics of Remote-Tracking Branches
> 
> 1. **<mark>Read-Only</mark>:** You cannot `git switch` to `remotes/origin/main` and make a commit. If you try, Git puts you in "detached HEAD" mode. You can only look at them.
> 
> 2. **<mark>Local Cache</mark>:** They exist entirely on your hard drive (inside `.git/refs/remotes/`). They do not automatically update when someone else pushes to GitHub. They only update when *you* run `git fetch` or `git pull`.
> 
> 3. **<mark>The `origin/HEAD -> origin/main` line</mark>:** This is **<mark><u>a symbolic pointer</u></mark>**. It just tells you: *"If I don't specify a branch, the default branch on the remote (`origin`) is `main`."*

---

### 1. `git fetch`

**<mark>Direction</mark>:** <mark>**Remote → <u>Local Git Database</u> (only)**</mark>.

**What it actually does:**

1. Contacts the remote server (GitHub).
2. Downloads any new commits, trees, and blobs that **<mark>you <u>don't have</u></mark>**.
3. Updates your **<mark>remote-tracking branches</mark>** (e.g., moves `origin/main` to the new commit).
4. **<mark><u>Does NOT touch</u> your <u>Working Directory</u>.</mark>**
5. **<mark><u>Does NOT touch</u> your <u>local branch</u> (`main`).</mark>**
6. **<mark><u>Does NOT touch</u> your <u>Index</u>.</mark>**

**Why use it?** To see what others have done **<mark>without affecting</mark>** your active work. You can safely run `git diff main origin/main` to see the differences.

**<mark><u>The Illusion to avoid</u>:</mark>** `fetch` does not update your files. Your `main.cpp` stays exactly as it was. It just updates the map of what the server has.

> Here is exactly where those commits, trees, and blobs go when you run `git fetch`.
> 
> ### The Short Answer
> 
> They go into your **local Git database** (the hidden `.git/objects` folder), and then Git updates your **remote-tracking branches** (like `origin/main`) to point to the new commits. 
> 
> They do **not** go into your commit history (your local `main`), and they do **not** go into your Index (Staging Area).
> 
> ### The Detailed Breakdown
> 
> When Git talks about the "local Git database," it means the `.git` folder. Specifically, the downloaded data is split into two parts:
> 
> #### 1. The Objects (The Data)
> 
> Git downloads the actual files (blobs), directories (trees), and snapshot metadata (commits) and shoves them into `.git/objects`. 
> 
> Think of this as a massive, content-addressable storage bin. It just holds raw data, indexed by its SHA-1 hash. At this point, the data is completely disconnected from any branch. It's just sitting in the database. It exists on your computer, but no branch is pointing to it yet.
> 
> #### 2. The Pointers (The Remote-Tracking Branches)
> 
> Once the objects are safely in the database, `git fetch` updates the remote-tracking branches (e.g., `origin/main`) inside `.git/refs/remotes/origin/main`. 
> 
> It changes the hash inside that file to point to the newly downloaded commit. 
> 
> ### What `git fetch` Does NOT Touch
> 
> To prevent illusions, remember what `fetch` leaves completely alone:
> 
> * **Your local history:** Your local `main` branch does not move. It stays exactly where it was.
> * **The Index (Staging Area):** It is untouched. Whatever you had staged is still staged.
> * **The Working Directory:** Your physical files on disk are untouched. You won't see the downloaded changes in your code editor.
> 
> ### The Visual
> 
> Let's say your local `main` is at Commit A, and the server (`origin`) has advanced to Commit C.
> 
> **Before `git fetch`:**
> 
> * **.git/objects:** Contains data up to Commit A.
> * **Local branch (`main`):** Points to Commit A.
> * **Remote-tracking (`origin/main`):** Points to Commit A.
> * **Working Directory:** Matches Commit A.
> 
> **After `git fetch`:**
> 
> * **.git/objects:** Now contains data for A, B, and C. (The new data is downloaded).
> * **Local branch (`main`):** Still points to Commit A. (History unchanged).
> * **Remote-tracking (`origin/main`):** Now points to Commit C. (Pointer updated).
> * **Working Directory:** Still matches Commit A. (Files unchanged).
> 
> ### Why do it this way?
> 
> This separation is why `fetch` is safe. It downloads the data into your database without forcing it into your active workspace. 
> 
> You can now inspect the downloaded data safely:
> 
> ```bash
> git diff main origin/main
> ```
> 
> Or, if you decide you want to integrate it, you run `git merge origin/main` (or `git pull`, which is just fetch + merge). The merge command is what finally takes the objects from the database, applies them to your local `main` branch, updates the Index, and alters your Working Directory files.

---

### 2. `git pull`

**Direction:** **<mark>Remote → <u>Local Git Database</u> → <u>Your Working Directory</u></mark>**.

**What it actually does:**
`git pull` **<mark>is <u>literally</u> just <u>a shortcut for two commands</u></mark>**:

1. `git fetch` (downloads the new commits and updates `origin/main`).
2. `git merge origin/main` (merges those remote changes into your current local branch).

**<mark><u>The Illusion to avoid</u>:</mark>** `pull` **<mark><u>does not</u></mark>** magically sync files. It attempts a **<mark>merge</mark>**. If you have local commits that the remote doesn't have, `pull` will create a **<mark>Merge Commit</mark>** (a 3-way merge). **<mark>If you have <u>uncommitted changes</u> that <u>conflict with the incoming files</u></mark>**, `pull` **<mark>will <u>abort and refuse to merge</u></mark>**, protecting your Working Directory. 

---

### 3. `git push`

**<mark>Direction:</mark>** <mark>**Local Git Database → Remote**</mark>.

**What it actually does:**

1. Contacts the remote server.
2. Compares your local branch (`main`) with the remote branch (`origin/main`).
3. If the remote has commits that you do not have locally (meaning someone else pushed while you were working), the push is **<mark><u>rejected</u></mark>**. **<mark>Git <u>will force you</u> to `pull` first</mark>**.
4. If your local branch is ahead, it uploads your new commit objects to the server.
5. Updates the server's branch to point to your new commit.

**<mark><u>The Illusion to avoid</u>:</mark>** `push` does not upload your Working Directory. It only uploads **<mark><u>commits</u></mark>**. If you edited a file but forgot to `git commit`, `push` will not send those changes. It also **<mark><u>does not merge</u></mark>** anything; it strictly updates the remote pointer, and only if it's a "fast-forward" (no divergence).

---

## 7. Summary Table

| Command         | Downloads Objects? | Updates `origin/main`? | Touches Local Branch?                | Touches Working Directory?                      | Purpose                                              |
|:--------------- |:------------------ |:---------------------- |:------------------------------------ |:----------------------------------------------- |:---------------------------------------------------- |
| **`git fetch`** | Yes                | Yes                    | **<mark><u>No</u></mark>**           | **<mark><u>No</u></mark>**                      | **<mark><u>Safely</u></mark>** download remote info. |
| **`git pull`**  | Yes                | Yes                    | **<mark><u>Yes</u></mark>** (merges) | **<mark><u>Yes</u></mark>** (if merge succeeds) | Update local work with remote.                       |
| **`git push`**  | No (uploads)       | No (updates server)    | No                                   | No                                              | Send local commits to remote.                        |

*(**<mark><u>Note</u></mark>**: `git push` updates the server's* branch, not your local `origin/main` immediately, though Git **<mark><u>usually</u></mark>** updates your local `origin/main` locally after a successful push).

---

## 8. Common Mistakes

| Mistake                                     | Reality                                                                                              |
|:------------------------------------------- |:---------------------------------------------------------------------------------------------------- |
| "Committing updates GitHub."                | No. `commit` is local. You must `push`.                                                              |
| "GitHub automatically updates my computer." | No. You must `pull` or `fetch`.                                                                      |
| "`git fetch` updates my files."             | No. It only updates `origin/main`. Your files are untouched.                                         |
| "`git pull` just downloads files."          | No. It fetches **<mark>and <u>merges</u></mark>**. It can create a merge commit or cause a conflict. |

---

## 9. Wrap-up

A local repository is on your computer. A remote repository is online.

They are connected, but not the same place. Git does not sync them automatically. You control the movement:

- **`git push`** = send local commits to GitHub.
- **`git pull`** = fetch from GitHub and merge into your local branch.
- **`git fetch`** = download from GitHub without touching your local branch or files.

> **<mark>Local <u>does not automatically</u> mean remote. Remote <u>does not automatically</u> mean local.</mark>**

---

📌 **Summary**

| Question                                     | Answer                                                                         |
|:-------------------------------------------- |:------------------------------------------------------------------------------ |
| What is a local repository?                  | The Git project on your computer.                                              |
| What is a remote repository?                 | The online copy, usually on GitHub.                                            |
| What is `origin`?                            | The default nickname for the remote URL.                                       |
| What does `git fetch` do?                    | Downloads remote commits and updates `origin/main`. Does not touch your files. |
| What does `git pull` do?                     | `fetch` + `merge` (or rebase). Updates your files.                             |
| What does `git push` do?                     | Uploads your local commits to the remote server.                               |
| Does `commit` update GitHub?                 | No. Only `push` updates GitHub.                                                |
| Does GitHub update your files automatically? | No. You must `pull` or `fetch`.                                                |
