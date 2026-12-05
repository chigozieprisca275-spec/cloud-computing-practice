# Git and GitHub Practice Notes

## 1. What is Git?

Git is a version control system. It helps track changes made to files in a project, save snapshots of work, review previous changes, and collaborate with other people. Git works locally on a computer and does not require an internet connection for basic version control.

## 2. What is GitHub?

GitHub is an online platform where developers can host Git repositories, share projects, collaborate, and review code.

## 3. Difference between Git and GitHub

* **Git:** Tracks changes and manages versions of files locally on a computer.
* **GitHub:** Hosts Git repositories online and provides collaboration tools.

## 4. Important Git Terms

* **Repository:** A project folder tracked by Git.
* **Commit:** A saved snapshot of selected changes.
* **Staging:** Selecting the changes to include in the next commit.
* **Branch:** A separate line of work within a repository.
* **Remote:** A connection to another repository, often hosted on GitHub.
* **Push:** Sends local commits to a remote repository.
* **Pull:** Downloads and integrates changes from a remote repository.
* **Clone:** Creates a local copy of an existing remote repository.
* **Pull request:** Proposes changes from one branch to another for review.

## 5. Basic Git Workflow

1. Create or edit files.
2. Check the changes.
3. Stage the files.
4. Commit the changes.
5. Push the commits to GitHub.

## 6. Useful Git Commands

### Check your location and files

```bash
pwd
ls -la
```

* `pwd` shows the current working directory.
* `ls -la` lists files and folders, including hidden entries.

### Check repository status

```bash
git status
```

Shows the current state of the repository, including modified, staged, and untracked files.

### Initialise a repository

```bash
git init
```

Initialises Git in the current project directory. It creates Git metadata but does not automatically add or commit files.

### Configure your Git identity

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Sets the name and email recorded in your commits. Replace the examples with your own details.

### Stage a file

```bash
git add README.md
```

Selects the file for the next commit.

### Review staged changes

```bash
git diff --staged
```

Shows the changes selected for the next commit.

### Commit changes

```bash
git commit -m "Add project description"
```

Creates a commit with a descriptive message.

### View commit history

```bash
git log --oneline
```

Displays a short version of the commit history.

### Check the remote repository

```bash
git remote -v
```

Shows the remote repository connections.

### Check the current branch

```bash
git branch --show-current
```

Displays the branch currently in use.

### Push changes to GitHub

```bash
git push -u origin master
```

Pushes the local master branch to the remote named origin. Use your actual branch name if it is different, for example main.

## 7. Branches and Collaboration

A branch allows you to work on changes separately without immediately changing the original branch.

Create and switch to a new branch:

```bash
git switch -c docs/notes
```

View available branches:

```bash
git branch
```

A pull request allows someone to review proposed changes before they are merged into another branch.

## 8. Other Useful Commands

```bash
git fetch origin
git pull --ff-only
git restore --staged README.md
git stash list
git revert COMMIT_ID
```

* `git fetch origin` downloads information about remote changes without integrating them into the current branch.
* `git pull --ff-only` fetches and integrates changes only when a fast forward update is possible.
* `git restore --staged README.md` removes a file from staging while keeping its working changes.
* `git stash list` displays saved stashes.
* `git revert COMMIT_ID` creates a new commit that reverses the changes from an earlier commit.

**Note:** Use commands that can discard work carefully. Check `git status` and `git diff` before making changes.

## 9. My Practical Git and GitHub Experience

During my practical sessions, I:

* Created a local project folder called Aurora.
* Initialised Git in the project.
* Created a GitHub repository called Aurora.
* Connected my local repository to GitHub.
* Used a personal access token to authenticate when pushing.
* Pushed my project to GitHub.
* Renamed the repository to cloud-computing-practice.
* Created a main README file introducing my cloud computing practice.
* Created Bash, Linux, and git-and-github folders to organise my notes.

I am continuing to practise repository organisation, branches, commits, and collaboration.

## 10. Mistakes I Fixed

* **Author identity unknown:** My first commit failed because Git did not know who I was. I fixed it by setting my name and email with `git config --global`.
* **Authentication failed:** My first push was rejected because GitHub no longer accepts account passwords for Git operations. I fixed it by generating a personal access token and using it at the password prompt.

## 11. Important Reminders

* Always check `git status` before committing.
* Use clear commit messages.
* Review changes before staging and committing.
* Never upload passwords, access tokens, or private information.
* Keep your repository organised.
* Do not force push when you do not understand why a push was rejected.
<img width="1920" height="1080" alt="git 1" src="https://github.com/user-attachments/assets/8b65caf2-efc6-4218-b835-3d56009cc396" />
<img width="1920" height="1080" alt="git 2" src="https://github.com/user-attachments/assets/5df52b58-1978-40ea-8587-29e749bd609c" />
<img width="1920" height="1080" alt="git 3" src="https://github.com/user-attachments/assets/2e1b87fc-de04-4347-a4b7-e09a725d8095" />
<img width="1542" height="1077" alt="git 4" src="https://github.com/user-attachments/assets/a7c82f59-469c-4f0e-972e-79c49847a63d" />
<img width="1920" height="1080" alt="git 5" src="https://github.com/user-attachments/assets/f704658b-753e-488b-9043-450f843c1ac2" />
<img width="1642" height="1002" alt="git 6" src="https://github.com/user-attachments/assets/0e686742-6347-451d-8024-b1e3272832a7" />
<img width="1917" height="1007" alt="git 7" src="https://github.com/user-attachments/assets/110652bc-30e8-4279-ba05-0852ff79b723" />
<img width="1666" height="638" alt="git 8" src="https://github.com/user-attachments/assets/db657007-7fff-4416-b335-c6dd4080e93a" />
