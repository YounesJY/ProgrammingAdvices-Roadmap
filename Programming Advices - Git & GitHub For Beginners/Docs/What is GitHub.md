# What is GitHub?

## 1. Introduction

So far, we used Git mostly on our own computer. We created commits, branches, merged changes, and fixed mistakes.

But there is still one big problem: **<mark>your project is <u>only on your computer</u>.</mark>**

- If your computer breaks, the project may be gone.
- If another developer wants to work with you, they cannot easily access your project.
- If you want to show your work to a teacher, company, or client, you need a place to share it.

This is where GitHub comes in. **<mark>GitHub allows you to <u>put your Git project online</u></mark>**.

---

## 2. The Concept

GitHub is a website that stores Git repositories online.

| Tool       | Role                                                                 |
|:---------- |:-------------------------------------------------------------------- |
| **Git**    | The tool that tracks changes and saves history locally.              |
| **GitHub** | The online place that stores a copy of that project on the internet. |

**The most important idea:**

> **<mark>Git is <u>the tool</u>. GitHub is <u>the online place</u>.</mark>**

---

## 3. Mental Model: Notebook and Cloud Shelf

Think of Git like a **notebook**. Inside the notebook, you write every important version of your project. Each commit is a saved page.

Think of GitHub like a **cloud shelf**. You place your notebook on that shelf so it is not only on your desk anymore.

| Concept     | Analogy                                       |
|:----------- |:--------------------------------------------- |
| Git         | Your notebook                                 |
| GitHub      | The online shelf where the notebook is stored |
| Local Copy  | The notebook on your desk                     |
| Remote Copy | The notebook on the cloud shelf               |

Later, you can send changes from your computer to GitHub, and bring changes from GitHub back to your computer.

---

## 4. Git vs. GitHub

### Git

- Installed on your computer.
- Can work without the internet.
- Responsible for commands like `git init`, `git status`, `git add`, `git commit`, `git log`, `git branch`, and `git merge`.
- Tracks the history of your project.

### GitHub

- Online platform.
- Needs the internet.
- Allows you to store repositories, share projects, work with a team, review changes, open Pull Requests, and build a portfolio.

> **<mark>GitHub <u>does not replace</u> Git. GitHub works with Git.</mark>**

---

## 5. Simple Example

Imagine this project on your computer:

```text
my-project
├── main.cpp
├── calculator.cpp
└── README.md
```

You already have local commits:

```bash
git log --oneline
```

```text
a1b2c3d Add calculator functions
e4f5g6h Add README file
i7j8k9l Initial commit
```

At this point, **<mark>Git knows your project, but GitHub<u> does not</u>.</mark>**

The project exists locally only. To put it online, you will later create a repository on GitHub and connect it using commands like:

```bash
git remote add origin <repository-url>
git push -u origin main
```

*(For now, focus on the idea, not the commands.)*

| Concept               | Meaning                         |
|:--------------------- |:------------------------------- |
| **Local repository**  | The project on your computer.   |
| **GitHub repository** | The online copy of the project. |

---

## 6. Why Do We Use GitHub?

| Reason               | Detail                                                                     |
|:-------------------- |:-------------------------------------------------------------------------- |
| **1. Backup**        | Your project is not only on your computer. A copy is saved online.         |
| **2. Sharing**       | You can send your project link to a teacher, teammate, client, or company. |
| **3. Collaboration** | More than one developer can work on the same project.                      |
| **4. Code Review**   | Developers open Pull Requests; others review before merging.               |
| **5. Portfolio**     | Your GitHub profile shows your projects to employers.                      |

---

## 7. Common Mistake

**Do not say:**

> *"I will upload my code to Git."*

**Git is not the website.**

**Better say:**

> *"I will push my code to GitHub."*
> *"I will upload my repository to GitHub."*

Git is the tool. GitHub is the platform.

---

## 8. Wrap-up

GitHub is an online platform for Git repositories.

- Git tracks your project history.
- GitHub stores the project online, making it easier to share and collaborate.

> **Git = local version control. GitHub = online repository hosting.**

In this lesson, we only understood what GitHub is. We did not push code yet. That comes next.

---

📌 **Summary**

| Question                       | Answer                                                   |
|:------------------------------ |:-------------------------------------------------------- |
| What is GitHub?                | A website that stores Git repositories online.           |
| Does GitHub replace Git?       | No. GitHub works with Git.                               |
| What does Git do?              | Tracks changes and saves history locally.                |
| What does GitHub do?           | Stores the project online for sharing and collaboration. |
| Does Git need the internet?    | No. Git works offline.                                   |
| Does GitHub need the internet? | Yes.                                                     |
| The analogy?                   | Git = notebook. GitHub = cloud shelf.                    |
| The correct phrasing?          | "Push code to GitHub," not "upload code to Git."         |
