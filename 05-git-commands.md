# Git Commands

Essential version control commands for everyday development workflow.

| Command | Purpose |
| :--- | :--- |
| `git --version` | Check Git version |
| `git init` | Initialize local Git repository |
| `git clone URL` | Clone remote repository |
| `git status` | Check working tree and staging status |
| `git add .` | Stage all modified and new files |
| `git add file.java` | Stage a specific file |
| `git commit -m "message"` | Commit staged changes with message |
| `git push` | Push committed changes to remote repository |
| `git pull` | Pull and integrate latest changes from remote |
| `git fetch` | Fetch branches and tags from remote without merging |
| `git branch` | List local branches |
| `git branch branch-name` | Create a new branch |
| `git checkout branch-name` | Switch to an existing branch |
| `git switch branch-name` | Switch branch (modern Git syntax) |
| `git switch -c feature/name` | Create and switch to new branch |
| `git merge branch-name` | Merge specified branch into current branch |
| `git log --oneline` | View commit history in concise one-line format |
| `git diff` | View unstaged code differences |
| `git stash` | Temporarily shelve uncommitted changes |
| `git stash pop` | Restore and un-shelve stashed changes |
| `git reset --soft HEAD~1` | Undo last commit while keeping changes staged |
| `git remote -v` | Show remote repositories and their URLs |

---

### Standard Everyday Workflow
```cmd
git status
git add .
git commit -m "Add user authentication"
git push origin main
```
