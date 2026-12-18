<div align="center">

# 🚀 DevOps Practical Notes: Git & GitHub Mastery

**A clean, interactive command reference for Version Control, Branching, Merging, and Remote Collaboration.**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Shell](https://img.shields.io/badge/Git%20Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Status](https://img.shields.io/badge/Practicals-7%2F7%20Completed-success?style=for-the-badge)

---

[Quick Start](#-quick-start-configuration) • [Practicals](#-interactive-practical-modules) • [Cheat Sheet](#-quick-reference-cheat-sheet) • [Viva Prep](#-viva--exam-quick-prep)

</div>

---

## ⚙️ Quick Start Configuration

Before running any practical, replace the placeholders with your own GitHub details:

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"
git config --list
```

> **Tip:** Replace `<your-username>`, `<your-email@example.com>`, and `<repository-name>` in the commands below with your actual account and repository details.

---

## 📚 Interactive Practical Modules

Click any section below to expand its step-by-step terminal commands.

<details>
<summary><b>1. Exploring Git Commands – Setting Up Git Repository</b></summary>

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"
git config --list

mkdir collaborative-project
cd collaborative-project
git init
git status
```
</details>

<details>
<summary><b>2. Exploring Git Commands – Creating and Committing Changes</b></summary>

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"

mkdir commit-demo
cd commit-demo
git init

touch demo.txt
git status
git add .
git status
git commit -m "Initial commit with demo.txt"

echo "Added line inside demo.txt" > demo.txt
git status
git add .
git commit -m "Updated demo.txt content"

git log --oneline
git status
```
</details>

<details>
<summary><b>3. Exploring Git Commands – Branching and Merging</b></summary>

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"

mkdir c1
cd c1
git init

touch demo.txt
git add .
git commit -m "initial commit"
git branch -M main

git branch b1
git checkout b1
touch index.html
git add .
git commit -m "added index.html"

git checkout main
git merge b1
ls
```
</details>

<details>
<summary><b>4. Implement GitHub Operations – Cloning a Repository</b></summary>

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"

cd ~
mkdir d1
cd d1

git clone [https://github.com/](https://github.com/)<your-username>/<repository-name>.git
cd <repository-name>
ls -la
git remote -v
git status
```
</details>

<details>
<summary><b>5. Implement GitHub Operations – Making Changes and Creating a Branch</b></summary>

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"

cd ~
mkdir branch-demo
cd branch-demo
git clone [https://github.com/](https://github.com/)<your-username>/<repository-name>.git
cd <repository-name>

git branch
git checkout -b feature-branch

echo "New feature added on branch" > feature.txt
git status
git add .
git commit -m "Added feature.txt on feature-branch"

git push -u origin feature-branch

git branch -a
git log --oneline --graph --all
```
</details>

<details>
<summary><b>6. Implement GitHub Operations – Push / Pull Changes to GitHub</b></summary>

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"

mkdir c2
cd c2
git init

touch sample.txt
git add .
git commit -m "Initial commit"

git remote add origin [https://github.com/](https://github.com/)<your-username>/<repository-name>.git
git branch -M main
git push -u origin main

git pull origin main
```
</details>

<details>
<summary><b>7. Demonstrate a Practical on Version Control Tools</b></summary>

```bash
git config --global user.name "<your-username>"
git config --global user.email "<your-email@example.com>"

mkdir g1
cd g1
git init

echo "version 1: hello" > file3.txt
git add .
git commit -m "first"

echo "version 2: updated" >> file3.txt
git add .
git commit -m "second"

echo "version 3: final" >> file3.txt
git diff
git add .
git commit -m "third"

git log --oneline
```
</details>

---

## ⚡ Quick Reference Cheat Sheet

| Command | Description |
| :--- | :--- |
| `git init` | Initializes a new local Git repository |
| `git clone <url>` | Downloads an existing remote repository with full history |
| `git status` | Shows staged, unstaged, and untracked files |
| `git add .` | Stages all changes in the current directory |
| `git commit -m "msg"` | Records staged changes with a descriptive message |
| `git diff` | Displays line-by-line differences in unstaged files |
| `git branch <name>` | Creates a new branch |
| `git checkout -b <name>` | Creates and switches to a new branch |
| `git merge <name>` | Merges the specified branch into the current branch |
| `git push -u origin main` | Uploads local commits and sets the upstream tracking branch |
| `git pull origin main` | Fetches and merges remote changes into the current branch |
| `git log --oneline --graph` | Displays a compact visual commit history |

---

## 🎯 Viva & Exam Quick Prep

<details>
<summary><b>What is the difference between <code>git init</code> and <code>git clone</code>?</b></summary>
<br>
<code>git init</code> creates a brand new, empty local repository from scratch. <code>git clone</code> copies an existing remote repository along with its complete commit history, branches, and remote configuration.
</details>

<details>
<summary><b>What is the difference between <code>git fetch</code> and <code>git pull</code>?</b></summary>
<br>
<code>git fetch</code> downloads new commits from the remote repository without modifying your working directory. <code>git pull</code> runs <code>git fetch</code> followed immediately by <code>git merge</code> to integrate those changes into your current branch.
</details>

<details>
<summary><b>Why does <code>git push</code> sometimes get rejected?</b></summary>
<br>
If remote commits exist that you do not have locally, Git rejects the push to prevent overwriting history. Run <code>git pull</code> first, resolve any merge conflicts, and then run <code>git push</code>.
</details>

---

<div align="center">
  <sub>Maintained as a clean reference for DevOps practical examinations and Git workflows.</sub>
</div>
