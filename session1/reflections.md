# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history provides a chronological record of every change made to a project, showing what was modified, when it happened, and who made the update. During software maintenance, this record is essential when a bug appears unexpectedly and developers need to trace back through earlier snapshots to pinpoint the exact change that introduced the problem. For example, in my `scm-lab-evidence` repository, I can trace each milestone through my commit log, including `"Add README for SCM evidence repository"`, `"Add student name to README"`, `"Add .gitignore"`, and `"Add Session 1 notes"`. If an accidental edit or misconfiguration entered `README.md` or `.gitignore`, I could quickly identify the specific commit responsible and restore or fix it without guessing.

## Q2. Difference between Git and GitHub
Git is a distributed version control tool installed locally on my computer that tracks file changes, manages branches, and saves commit snapshots offline. GitHub is an online hosting platform built around Git repositories that adds web-based collaboration features such as pull requests, issue tracking, and automated workflows. With my `scm-lab-evidence` repository, I used Git through the command line to initialize the repo, make local commits, and merge branches before pushing the history to GitHub for remote storage and syncing. In contrast, with my GitHub Skills *Introduction to GitHub* exercise repository, I worked entirely through GitHub's browser interface using its pull request workflow and automated bot checks without running local Git commands.

## Q3. What risk does using a branch and pull request reduce?
Working on a separate branch and opening a pull request reduces the risk of introducing untested, incomplete, or broken changes directly into the `main` branch. Isolating changes on a branch keeps the primary codebase stable so other developers are not disrupted while new work is still in progress. A pull request also establishes a controlled review checkpoint where changes can be inspected, discussed, and verified by automated checks or teammates before merging into `main`.

## Q4. Commands that changed only my computer vs. commands that changed GitHub
Most of the commands I ran affected only my local computer, including `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, and `git restore`, along with read-only inspection commands like `git status`, `git diff`, and `git log`. Even `git remote add origin` only updated my local repository configuration to store the remote URL, while `git clone` and `git pull` downloaded data from GitHub to modify files and history locally without altering the remote repository. The only command that changed my repository on GitHub was `git push` (including `git push -u origin main`), which uploaded my local commits—and later the simulated teammate commit—to the remote server.

## Concept Table

| Term | Definition |
| :--- | :--- |
| **Repository** | A project folder along with its complete commit history and version-tracking metadata. |
| **Working tree (working directory)** | The current set of project files visible in your folder that you actively view and edit. |
| **Staging area (index)** | An intermediate list where you select specific modified files to include in your next commit. |
| **Commit** | A saved snapshot of staged changes recorded in the repository with a message, author, and timestamp. |
| **Branch** | A movable pointer to an independent line of commits used to work on changes in parallel. |
| **Merge** | The operation of combining commits and file changes from two branches into one. |
| **Remote** | A hosted copy of a repository stored on another server, such as `origin` on GitHub, used for sharing and backup. |
| **Push / Pull / Clone** | `Push` uploads local commits to a remote, `pull` downloads and integrates remote commits locally, and `clone` copies a remote repository to your computer for the first time. |

## Evidence Screenshots

### E1: Git Version and Config
![Git version and config](screenshots/e1_screenshots.png)

### E2: GitHub Skills Completion
![GitHub Skills completion 1](screenshots/e2_screenshots1.png)
![GitHub Skills completion 2](screenshots/e2_screenshots2.png)

### E3: Local Branch and Merge Graph
![Log before merge 1](screenshots/e3_screenshots1.png)
![Log before merge 2](screenshots/e3_screenshots2.png)
![Log before merge 3](screenshots/e3_screenshots3.png)
![Log after merge](screenshots/e3_screenshots4.png)

### E4: GitHub Commit History
![GitHub commit history 1](screenshots/e4_screenshots1.png)
![GitHub commit history 2](screenshots/e4_screenshots2.png)