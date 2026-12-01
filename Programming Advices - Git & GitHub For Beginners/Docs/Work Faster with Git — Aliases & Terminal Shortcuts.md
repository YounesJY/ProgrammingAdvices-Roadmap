# Work Faster with Git — Aliases & Terminal Shortcuts

## 1. The Problem

Daily Git use means typing the same commands repeatedly:

```bash
git status
git add .
git commit -m "message"
git push
git log --oneline --graph
```

Two independent shortcut systems exist: **Bash aliases** (shell-level) and **Git aliases** (Git-level). They differ in where they work and how they are invoked.

---

## 2. Two Kinds of Aliases

|                                               | Bash Alias           | Git Alias                                        |
| --------------------------------------------- | -------------------- | ------------------------------------------------ |
| Defined in                                    | `~/.bashrc`          | `~/.gitconfig` (via `git config`)                |
| Invoked as                                    | `gs`                 | `git st`                                         |
| Works in                                      | Bash / Git Bash only | Any terminal, any shell, any tool that calls Git |
| Can chain arbitrary shell commands            | Yes (`&&`, pipes)    | Limited; needs `!` prefix for shell execution    |
| Applies to                                    | The shell session    | Git itself, globally or per-repo                 |
| Survives shell change (zsh, fish, PowerShell) | No                   | Yes                                              |

The distinction matters: a Bash alias is a *shell* shortcut; a Git alias is a *Git* shortcut. If you switch shells or work in Visual Studio's terminal, only Git aliases follow you.

---

## 3. Bash Aliases

### 3.1 Basic form

```bash
alias gs='git status'
```

Now `gs` runs `git status` — same command, less typing.

### 3.2 Chaining with `&&`

```bash
alias gam='git add . && git commit -m'
```

`gam "Fix login validation"` expands to:

```bash
git add . && git commit -m "Fix login validation"
```

The `&&` means: **run the second command only if the first succeeds.** If `git add` fails, no commit happens. This is the correct chaining operator — `;` would run the commit regardless, which is wrong.

### 3.3 Useful set

```bash
alias gs='git status'
alias ga='git add'
alias gaa='git add .'
alias gam='git add . && git commit -m'
alias gp='git push'
alias gpl='git pull'
alias gb='git branch'
alias gsw='git switch'
alias gnew='git switch -c'
alias gl='git log --oneline --graph --decorate --all'
```

### 3.4 Making them permanent

Typing an alias into the terminal lasts only for that session. To persist:

```bash
code ~/.bashrc
```

Add the alias lines, save, then reload:

```bash
source ~/.bashrc
```

Closing and reopening the terminal also works, but `source` is faster.

---

## 4. Git Aliases

Git has its own alias system, configured through `git config`. The shortcut is invoked as `git <alias>`.

### 4.1 Basic form

```bash
git config --global alias.st status
```

Now `git st` runs `git status` — in **any terminal**, regardless of shell.

### 4.2 Why prefer Git aliases for portability

| Scenario                                                  | Bash alias works? | Git alias works? |
| --------------------------------------------------------- | ----------------- | ---------------- |
| Git Bash                                                  | Yes               | Yes              |
| zsh / fish                                                | No                | Yes              |
| Visual Studio terminal                                    | No                | Yes              |
| VS Code integrated terminal (non-Bash)                    | No                | Yes              |
| SSH session on another machine (same `.gitconfig` synced) | No                | Yes              |
| Script that calls `git`                                   | No                | Yes              |

Bash aliases are tied to one shell's config file. Git aliases are tied to Git's own config, which follows you across shells and tools.

### 4.3 Chaining commands in Git aliases

Git aliases do not use `&&` directly. To run a shell command, prefix with `!`:

```bash
git config --global alias.gam '!git add . && git commit -m'
```

Usage:

```bash
git gam "Fix login validation"
```

The `!` tells Git: *this alias is a shell command, not a Git subcommand.* Everything after `!` is executed by the shell.

Without `!`, Git tries to interpret the value as Git subcommands and fails when it meets `&&`.

### 4.4 A practical Git alias set

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.sw switch
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.last 'log -1 HEAD'
git config --global alias.lg 'log --oneline --graph --decorate --all'
git config --global alias.unstage 'reset HEAD --'
git config --global alias.gam '!git add . && git commit -m'
```

Then:

```bash
git st
git lg
git gam "message"
```

### 4.5 Where Git aliases live

```bash
git config --global --list        # show all global config, including aliases
git config --global --get-regexp alias   # show only aliases
```

They are stored in `~/.gitconfig` (or `~/.config/git/config`). Editing that file directly works too — `git config` is just a safer interface.

---

## 5. Choosing Between Them

| Need                                                            | Use                                                                               |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Shortcut that works everywhere, in any shell                    | **Git alias**                                                                     |
| Shortcut that chains shell commands with pipes or complex logic | **Bash alias** (or Git alias with `!`)                                            |
| Shortcut for non-Git commands (`ls -la`, `cd` shortcuts)        | **Bash alias**                                                                    |
| Shortcut for a Git subcommand with fixed flags                  | **Git alias**                                                                     |
| Shortcut for a Git command sequence                             | Either — Bash alias for shell-native chaining, Git alias with `!` for portability |

**Practical combination:** Git aliases for Git commands (portable), Bash aliases for shell-level conveniences (chaining, non-Git commands).

---

## 6. Terminal Shortcuts (Independent of Aliases)

These work in Bash / Git Bash regardless of aliases:

| Shortcut   | Action                                               |
| ---------- | ---------------------------------------------------- |
| `↑`        | Previous command                                     |
| `Ctrl + R` | Search command history — type part of an old command |
| `Tab`      | Auto-complete file, folder, or command names         |
| `Ctrl + L` | Clear the screen (same as `clear`)                   |
| `Ctrl + A` | Jump to beginning of the line                        |
| `Ctrl + E` | Jump to end of the line                              |
| `Ctrl + U` | Delete from cursor to beginning of line              |
| `Ctrl + K` | Delete from cursor to end of line                    |
| `Ctrl + W` | Delete the word before the cursor                    |

`Ctrl + R` is the highest-value one: it replaces remembering full command syntax with remembering a fragment.

---

## 7. Rules for Good Aliases

| Rule                               | Why                                                                                     |
| ---------------------------------- | --------------------------------------------------------------------------------------- |
| Alias only what you use frequently | An alias you forget is dead weight                                                      |
| Alias long, repetitive commands    | `git log --oneline --graph --decorate --all` → `gl` is the ideal case                   |
| Keep names recognizable            | `gs`, `ga`, `gp` map cleanly to the underlying command; cryptic names cost recall       |
| Understand the real command first  | An alias hides the command; if you don't know what it runs, debugging becomes guesswork |
| Don't alias everything             | A wall of aliases is harder to maintain than typing `git status`                        |
| Prefer Git aliases for portability | They survive shell changes and work in IDE terminals                                    |

---

## 8. Practice

Add to `~/.bashrc`:

```bash
alias gs='git status'
alias gam='git add . && git commit -m'
alias gp='git push'
alias gpl='git pull'
alias gsw='git switch'
alias gnew='git switch -c'
alias gl='git log --oneline --graph --decorate --all'
```

Reload:

```bash
source ~/.bashrc
```

Then add the portable equivalents:

```bash
git config --global alias.st status
git config --global alias.lg 'log --oneline --graph --decorate --all'
git config --global alias.gam '!git add . && git commit -m'
```

Verify both systems work:

```bash
gs              # Bash alias
git st          # Git alias
gl              # Bash alias
git lg          # Git alias
```

---

📌 **Summary**

| Question                               | Answer                                                                            |
| -------------------------------------- | --------------------------------------------------------------------------------- |
| What is a Bash alias?                  | A shell-level shortcut defined in `~/.bashrc`, invoked as `gs`                    |
| What is a Git alias?                   | A Git-level shortcut defined via `git config`, invoked as `git st`                |
| Which is portable?                     | Git aliases — they work in any shell, any terminal, any tool calling Git          |
| How to chain commands in Bash aliases? | `&&` — second command runs only if the first succeeds                             |
| How to chain commands in Git aliases?  | Prefix with `!` to run a shell command: `alias.gam '!git add . && git commit -m'` |
| Where do Bash aliases persist?         | `~/.bashrc`, reloaded with `source ~/.bashrc`                                     |
| Where do Git aliases persist?          | `~/.gitconfig`, managed with `git config --global alias.<name>`                   |
| Most useful Git alias?                 | `lg` for `log --oneline --graph --decorate --all`                                 |
| Most useful terminal shortcut?         | `Ctrl + R` for history search                                                     |
| Rule for aliases                       | Alias only frequent, long, repetitive commands — and know the real command first  |
