# Linux Notes

## 1. Introduction to Linux

Linux is an open source operating system widely used in cloud computing, servers, networking and software development.

Linux allows users to interact with the system through commands entered in the terminal.

## 2. Basic Linux Commands

* `pwd`: Displays the current working directory.
* `ls`: Lists files and directories.
* `ls -l`: Displays files in a detailed list format.
* `ls -a`: Displays all files, including hidden files.
* `ls -la`: Displays all files, including hidden files, in a detailed list format.
* `cd`: Changes the current directory.
* `cd ..`: Moves up one level to the parent directory.
* `cd /`: Moves to the root directory.
* `cd ~`: Takes you to your home directory.
* `cd -`: Returns to the previous directory.

## 3. Creating Files and Directories

* `touch filename`: Creates an empty file.
* `mkdir foldername`: Creates a new directory.
* `cp`: Copies files or directories.
* `mv`: Moves or renames files and directories.
* `rm`: Removes files.
* `rmdir`: Removes an empty directory.

**Note:** `rm` deletes files permanently, so check the file name with `ls` before you run it.

## 4. Linux Paths

A path is the location of a file or directory in the Linux system.

### Absolute Path

An absolute path gives the complete location of a file or directory, starting from the root directory `/`.

Example:

```bash
/home/chigozie/Documents
```

### Relative Path

A relative path describes the location of a file or directory in relation to the current working directory. For example, if you are in `/home/chigozie`, the relative path `Documents` points to `/home/chigozie/Documents`.

## 5. Linux Users and Permissions

Linux uses users and groups to manage access to files and directories.

* **Root:** The administrator account with full system privileges.
* **sudo:** Allows an authorised user to run commands with elevated privileges.
* **Permissions:** Control who can read, write or execute a file.

## 6. Changing File Permissions

`chmod` is used to change file permissions.

Example:

```bash
chmod u+x script.sh
```

This adds execute permission for the file owner.

## 7. Important Linux Concepts

* **Terminal:** An interface used to enter and execute commands.
* **Directory:** A folder used to organise files.
* **Root Directory:** The main directory in the Linux file system, represented by `/`.
* **Home Directory:** The personal directory assigned to a user.
* **Hidden Files:** Files whose names begin with a dot (`.`).

## 8. My Practical Linux Experience

During my practical sessions in Ubuntu, I:

* Moved into my Aurora project folder with `cd` and checked my location with `pwd`.
* Created a folder called Bash with `mkdir`.
* Created a file with `touch` and listed it with `ls`.
* Wrote a few lines in a file using `vim` and read them back with `cat`.
* Removed a file with `rm` and renamed another with `mv`.
* Moved back up one level with `cd ..`.

## 9. Mistakes I Fixed

* **Missing folder name:** I ran `mkdir` without a name, and Linux told me the required arguments were not provided. I fixed it by typing the folder name after the command.
* **Mistyped file names:** I mistyped file names more than once, and Linux showed "No such file or directory". I fixed it by checking the exact name with `ls` before running the command again.

I am continuing to practise navigating directories, managing files and understanding permissions.

<img width="1215" height="1076" alt="practice 2" src="https://github.com/user-attachments/assets/69cf3c4d-5ca3-46ce-9989-15dea0a90807" />
<img width="1555" height="1002" alt="practice 4" src="https://github.com/user-attachments/assets/87edb9c9-c008-45b9-916c-dca361f09e36" />
<img width="1917" height="1002" alt="practice 5" src="https://github.com/user-attachments/assets/5fbd3ab0-703d-41f0-ae76-021fc5b186b7" />
<img width="1907" height="1013" alt="practice 6" src="https://github.com/user-attachments/assets/5528f78e-b2f5-4897-a6f5-ef4670b20d07" />
<img width="1920" height="1080" alt="git 1" src="https://github.com/user-attachments/assets/c9e0d9d5-1117-487c-8889-a098eeeaea86" />
