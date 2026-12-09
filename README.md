# Git-vs-Github
This document is to understand what is Git and Github from scratch
<br>
Author- Saurabh Dhande

# Git vs GitHub

## What is Git?

**Git** is a Distributed Version Control System (DVCS). It is a tool that helps developers track changes in source code, scripts, Infrastructure as Code (Terraform), Kubernetes manifests, configuration files, and other project files.

### Simple Definition
Git acts like a timeline for your project. It allows you to:
- Track code changes
- Collaborate with other developers
- Restore previous versions if something goes wrong

### Why Git is Popular
- Free and Open Source
- Fast and Scalable
- Distributed Version Control System
- Widely used in software development

### Uses of Git

#### 1. Tracking History
Git records every change made to a project.

Example:
- Added Signup Page
- Added Login Button
- Fixed Help Section Bug

All these changes are stored in Git history and can be reviewed anytime.

#### 2. Collaboration
In large projects, multiple developers work on the same codebase. Git helps manage everyone's changes without overwriting each other's work.

Example:
- Developer A works on Authentication
- Developer B works on UI
- Developer C works on APIs

Git allows all changes to be combined safely.

---

## What is GitHub?

**GitHub** is a cloud-based platform where developers store and manage Git repositories.

Think of Git as the tool for version control, and GitHub as the website that hosts Git repositories online.

A project stored on GitHub is called a **Repository (Repo)**.

### Benefits of GitHub
- Store code online
- Collaborate with team members
- Share projects publicly
- Create pull requests
- Review code changes

GitHub Website:

```text
https://github.com
```

When creating a new repository, it is recommended to initialize it with a README file.

---

## What is a Repository (Repo)?

A Repository is a storage location for your project files and their complete version history.

Example:

```text
MyProject/
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## What is a Commit?

A Commit is a snapshot of your project at a specific point in time.

Workflow:

```text
Modify Code
      ↓
git add
      ↓
git commit
```

Example:

```bash
git commit -m "Added Login Page"
```

A commit helps you save and track changes in project history.

---

## README File

A README file contains project information such as:

- Project Description
- Installation Steps
- Usage Instructions
- Features

README files are written using **Markdown (.md)** syntax, not HTML.

Example:

```markdown
# My Project

This is my first GitHub project.

## Features
- Login
- Signup
- Dashboard
```

---

# Installing and Configuring Git

### Prerequisites

- Visual Studio Code
- Git for Windows (Git Bash)

Download Git:

```text
https://git-scm.com
```

---

## Git Configuration

### Configure Username

```bash
git config --global user.name "Your Name"
```

Sets the username associated with commits.

### Configure Email

```bash
git config --global user.email "your-email@example.com"
```

Sets the email associated with commits.

### Enable Colored Output

```bash
git config --global color.ui auto
```

Makes Git command output easier to read.

---

# Basic Git Commands

## 1. Clone

Used to copy a remote repository to your local machine.

```bash
git clone <repository-url>
```

Example:

```bash
git clone https://github.com/user/project.git
```

### View Files

```bash
ls
```

### View Hidden Files

```bash
ls -a
```

---

## 2. Status

Used to check the current state of the repository.

```bash
git status
```

### File States in Git

#### Untracked
Git is not tracking the file yet.

#### Modified
The file has been changed but not staged.

#### Staged
The file is ready for commit.

#### Unmodified
No changes since the last commit.

---

## 3. Add

Adds changes to the staging area.

Single file:

```bash
git add index.html
```

All files:

```bash
git add .
```

---

## 4. Commit

Saves staged changes to Git history.

```bash
git commit -m "Added homepage"
```

---

## 5. Push

Uploads local commits to the remote repository.

```bash
git push origin main
```

Where:
- origin = Remote repository
- main = Branch name

---

# Basic Git Workflow

```text
Create/Modify File
         ↓
     git status
         ↓
      git add .
         ↓
git commit -m "message"
         ↓
git push origin main
```

This is the most common Git workflow used by developers and DevOps/SRE engineers.

