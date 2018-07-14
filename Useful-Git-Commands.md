# Getting Started

### Clone the remote repo

```
git clone git@github.com:Back2bikes/attendance.git
```

# Updating Your Local Repo with Changes from the Remote

### git pull

*NOTE: Always commit your changes before performing a git pull, it will make for a smoother experience. *

Git pull is basically 'git fetch' followed by 'git merge'. It will pull down from a remote whatever you ask and instantly merge it into the branch you’re in when you make the request. This will most likely result in merge conflicts.

Git pull as often as possible to avoid a bigger headache.

**Git Pull or Git Pull Origin Develop?**

```
git pull origin develop
```

\'git pull origin develop' fetches a copy of the develop branch from the original repository, and merges it with the current branch you have checked out.

```
git pull
```

\'git pull' by default merges your checked out, local branch with the remote branch you created your local branch from.

If you have started branching off branches (PLEASE DON'T) then be very careful how you use git pull as you may not be pulling in all the updated changes. Otherwise either of the above commands are OK.

### git fetch 

Fetch is similar to pull, except it won’t do any merging. It creates a **local** copy of a remote branch. This is useful for viewing changes and anticipating potential merge conflicts that may arise when you are ready to merge the code. 

Git fetch as much as you want, it will not break the code you are working on.

```
git fetch origin develop
```

# Creating a Pull Request

### Push your branch to the remote repo (ensure you have committed all changes)

```
git push origin <name-of-your-branch>
```

### Go onto Github and create a pull request

# Branch Commands

### Create New Branch

```
git branch <branch-name>
```

### Switch To Branch

```
git checkout <branch-name>
```

### Create New Branch and Switch to it

```
git checkout -b <branch-name>
```

### View local and remote branches

```
git branch -a
```

### Delete a local branch

```
git branch -d <branch-name>
```

### Delete a remote branch

```
git push origin --delete <branch-name>
```

# Common Commands

### View Log

```
git log
```

### Check the status of files you have changed and need to be added/committed

```
git status
```

### Add one or more files to staging

```
git add <file-name>

## to add all files:

git add .
```

### Commit Changes to Head

```
git commit -m "commit message"
```

### Git Add and Commit at the same time 

```
git commit -a
```

# Useful Linux Commands

### History

```
history
```

### Executing commands from history

```
!<number>
```

 