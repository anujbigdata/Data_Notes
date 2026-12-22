# 🌟 Git & GitHub for Beginners

This guide explains the most important Git commands in very simple words.

---

## 🧑‍💻 1) Set your Git username

```bash
git config --global user.name "Anuj Singh"
```

- What it does: Saves your name for all future commits.
- Simple meaning: Git will remember, "This commit is by Anuj Singh."

## 📧 2) Set your Git email

```bash
git config --global user.email "anujsingh@gmail.com"
```

- What it does: Saves your email for all future commits.
- Simple meaning: Git will know which account you are using.

## 🔍 3) View all saved Git settings

```bash
git config --list
```

- What it does: Shows your saved Git settings.
- Simple meaning: You can check your username and email.

## 📊 4) Check project status

```bash
git status
```

- What it does: Shows files that are modified, new, or ready to commit.
- Simple meaning: It tells you, "What is happening in my project right now?"

## ➕ 5) Add all files to staging

```bash
git add .
```

- What it does: Adds all changed files to the staging area.
- Simple meaning: You are selecting everything to be included in the next commit.

## 📁 6) Add one specific file

```bash
git add file-name
```

- What it does: Adds only one file to the staging area.
- Simple meaning: You choose only that file to save.

## 💾 7) Save changes with a message

```bash
git commit -m "initial commit"
```

- What it does: Creates a commit with a message.
- Simple meaning: Your selected changes are saved permanently with a note.

## ⬇️ 8) Download a project from GitHub

```bash
git clone repo-link
```

- What it does: Copies a repository from GitHub to your computer.
- Simple meaning: You are downloading the project code locally.

## 🌿 9) Create and switch to a new branch

```bash
git checkout -b branch-name
```

- What it does: Creates a new branch and moves you into it.
- Simple meaning: You start working in a separate path without affecting main code.

## 🔄 10) Switch to main/master branch

```bash
git switch main
```

```bash
git switch master
```

- What it does: Moves you from your current branch to the main branch.
- Simple meaning: You go back to the main project branch.

## 🚀 11) Upload your branch to GitHub

```bash
git push origin branch-name
```

- What it does: Sends your local branch to GitHub.
- Simple meaning: Your work is now online for others to see or review.

## 🔁 12) Get latest updates from GitHub

```bash
git pull
```

- What it does: Downloads and merges the latest changes from the remote repository.
- Simple meaning: You update your local project with other people's latest work.

## 👀 13) See details of a commit

```bash
git show
```

- What it does: Shows the changes made in a commit.
- Simple meaning: You can view exactly what was added or removed.

## 🗑️ 14) Delete a merged local branch

```bash
git branch -d branch-name
```

- What it does: Deletes a local branch after it has been merged.
- Simple meaning: It removes the finished branch safely.

## 🗑️ 15) Delete a remote branch on GitHub

```bash
git push --delete origin branch-name
```

- What it does: Removes a branch from the GitHub repository.
- Simple meaning: The branch is deleted from the online repository.

---

## 🧭 Git Workflow Diagram

```mermaid
flowchart TB
    A[Start] --> B[Clone repo]
    B --> C[Create branch]
    C --> D[Edit files]
    D --> E[Add files]
    E --> F[Commit]
    F --> G[Push]
    G --> H[Open PR]
    H --> I[Merge]
    I --> J[Done]
```

---

## ✅ Quick Beginner Summary

- git config: Save your identity
- git status: See what changed
- git add: Select files for commit
- git commit: Save your work
- git clone: Download a project
- git checkout -b: Create a branch
- git push: Upload to GitHub
- git pull: Download latest changes
- git branch -d: Delete a finished local branch
- git push --delete origin: Delete a remote branch

---

## 🎯 Beginner Tip

Always follow this order:

```bash
git status
git add .
git commit -m "your message"
git push origin branch-name
```

This is the basic Git workflow for most beginner projects.
