# alx-pre_course
I'm now a ALX Student, this is my first repository as a full-stack engineer
# Essential Git Commands Reference

A comprehensive guide to the most commonly used Git commands for version control.

---

## Initial Setup

### Configure Git
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --list  # View all configurations
```

---

## Repository Initialization

### Create a New Repository
```bash
git init  # Initialize a new Git repository in current directory
```

### Clone an Existing Repository
```bash
git clone <repository-url>  # Clone a remote repository
git clone <repository-url> <directory-name>  # Clone into a specific directory
```

---

## Basic Snapshotting

### Check Status
```bash
git status  # Show the working tree status
git status -s  # Short format status
```

### Add Files to Staging
```bash
git add <file>  # Add specific file to staging area
git add .  # Add all changes in current directory
git add -A  # Add all changes in entire repository
git add *.js  # Add all JavaScript files
```

### Commit Changes
```bash
git commit -m "Commit message"  # Commit staged changes
git commit -am "Message"  # Add and commit tracked files in one step
git commit --amend  # Modify the last commit
```

### Remove Files
```bash
git rm <file>  # Remove file from working directory and staging area
git rm --cached <file>  # Remove from staging area but keep in working directory
```

---

## Branching and Merging

### Branch Management
```bash
git branch  # List all local branches
git branch <branch-name>  # Create a new branch
git branch -d <branch-name>  # Delete a branch (safe)
git branch -D <branch-name>  # Force delete a branch
git branch -m <old-name> <new-name>  # Rename a branch
git branch -a  # List all branches (local and remote)
```

### Switch Branches
```bash
git checkout <branch-name>  # Switch to a branch
git checkout -b <branch-name>  # Create and switch to a new branch
git switch <branch-name>  # Modern way to switch branches
git switch -c <branch-name>  # Create and switch to a new branch
```

### Merge Branches
```bash
git merge <branch-name>  # Merge specified branch into current branch
git merge --no-ff <branch-name>  # Merge with a merge commit
git merge --abort  # Abort a merge in case of conflicts
```

---

## Viewing History

### View Commit History
```bash
git log  # Show commit history
git log --oneline  # Compact one-line format
git log --graph  # Show branch graph
git log --graph --oneline --all  # Visual representation of all branches
git log -n 5  # Show last 5 commits
git log --author="Name"  # Filter by author
git log --since="2 weeks ago"  # Filter by date
git log <file>  # Show commits for specific file
```

### View Changes
```bash
git diff  # Show unstaged changes
git diff --staged  # Show staged changes
git diff <branch1> <branch2>  # Compare two branches
git diff <commit1> <commit2>  # Compare two commits
```

### Show Commit Details
```bash
git show <commit-hash>  # Show details of a specific commit
git show HEAD  # Show details of last commit
```

---

## Remote Repositories

### Manage Remotes
```bash
git remote  # List remote repositories
git remote -v  # List remotes with URLs
git remote add <name> <url>  # Add a new remote
git remote remove <name>  # Remove a remote
git remote rename <old-name> <new-name>  # Rename a remote
```

### Fetch and Pull
```bash
git fetch  # Download objects and refs from remote
git fetch <remote>  # Fetch from specific remote
git pull  # Fetch and merge changes from remote
git pull origin <branch>  # Pull from specific branch
git pull --rebase  # Pull and rebase instead of merge
```

### Push Changes
```bash
git push  # Push commits to remote repository
git push origin <branch>  # Push to specific branch
git push -u origin <branch>  # Push and set upstream
git push --all  # Push all branches
git push --tags  # Push all tags
git push --force  # Force push (use with caution!)
```

---

## Undoing Changes

### Discard Changes
```bash
git restore <file>  # Discard changes in working directory
git restore --staged <file>  # Unstage a file
git checkout -- <file>  # Old way to discard changes
```

### Reset Commits
```bash
git reset <file>  # Unstage a file
git reset --soft HEAD~1  # Undo last commit, keep changes staged
git reset --mixed HEAD~1  # Undo last commit, keep changes unstaged (default)
git reset --hard HEAD~1  # Undo last commit, discard all changes
git reset --hard <commit>  # Reset to specific commit
```

### Revert Commits
```bash
git revert <commit>  # Create new commit that undoes changes
git revert HEAD  # Revert the last commit
```

---

## Stashing

### Temporarily Save Changes
```bash
git stash  # Stash current changes
git stash save "Message"  # Stash with a message
git stash list  # List all stashes
git stash pop  # Apply and remove latest stash
git stash apply  # Apply latest stash without removing
git stash apply stash@{n}  # Apply specific stash
git stash drop  # Delete latest stash
git stash drop stash@{n}  # Delete specific stash
git stash clear  # Delete all stashes
```

---

## Tagging

### Create and Manage Tags
```bash
git tag  # List all tags
git tag <tag-name>  # Create a lightweight tag
git tag -a <tag-name> -m "Message"  # Create annotated tag
git tag -a <tag-name> <commit>  # Tag a specific commit
git show <tag-name>  # Show tag details
git push origin <tag-name>  # Push specific tag
git push origin --tags  # Push all tags
git tag -d <tag-name>  # Delete local tag
git push origin --delete <tag-name>  # Delete remote tag
```

---

## Advanced Commands

### Rebase
```bash
git rebase <branch>  # Rebase current branch onto another
git rebase -i HEAD~n  # Interactive rebase for last n commits
git rebase --continue  # Continue after resolving conflicts
git rebase --abort  # Abort rebase operation
```

### Cherry-pick
```bash
git cherry-pick <commit>  # Apply a specific commit to current branch
git cherry-pick <commit1> <commit2>  # Apply multiple commits
```

### Clean Untracked Files
```bash
git clean -n  # Dry run - show what would be deleted
git clean -f  # Delete untracked files
git clean -fd  # Delete untracked files and directories
```

---

## Useful Shortcuts and Tips

### Aliases
Set up shortcuts for common commands:
```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.lg "log --graph --oneline --all"
```

### Quick Commands
```bash
git commit --amend --no-edit  # Amend without changing message
git checkout -  # Switch to previous branch
git log --follow <file>  # Show history including renames
git blame <file>  # Show who changed each line
git reflog  # Show reference logs (useful for recovery)
```

---

## Common Workflows

### Feature Branch Workflow
```bash
git checkout -b feature/new-feature
# Make changes
git add .
git commit -m "Add new feature"
git push -u origin feature/new-feature
# Create pull request, then after merge:
git checkout main
git pull
git branch -d feature/new-feature
```

### Fixing Mistakes
```bash
# Undo last commit but keep changes
git reset --soft HEAD~1

# Change last commit message
git commit --amend -m "New message"

# Undo changes to a file
git restore <file>

# Recover deleted commits
git reflog
git checkout <commit-hash>
```

---

## Getting Help

```bash
git help <command>  # Open manual page for command
git <command> --help  # Same as above
git <command> -h  # Quick help summary
```

---

**Remember**: Always commit your work regularly and push to remote repositories to avoid data loss. When in doubt, create a new branch before making significant changes!
