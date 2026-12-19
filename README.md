# Learning_Git

# 1. Basic Git Commands
Git Command	                                                    Use
git --version	                                        Check Git version
"git config --global user.name ""Pankaj"""	            Set username
"git config --global user.email ""abc@gmail.com"""	    Set email
git config --list	                                    View Git configuration
git init	                                            Initialize a new Git repository
git status	                                            Check file status
git log	                                                Show commit history
git log --oneline	                                    Show commits in one line
git diff	                                            Show changes in files

# 2. Git Add and Commit Commands
These commands are used to save your code changes in Git.

Git Command	                                                    Use
git add filename	                                    Add a particular file
git add .	                                            Add all changed files
git add -A	                                            Stage all changes, including deletions
"git commit -m ""message"""	                            Commit staged changes

# 3. GitHub Remote Commands
These commands connect your local project with GitHub.

Git Command	                                                    Use
git remote -v	                                        Check remote repository URL
git remote add origin URL	                            Connect GitHub repository
git remote remove origin	                            Remove remote connection
git remote set-url origin URL	                        Change remote URL
git clone URL	                                        Download a repository
git push origin main	                                Upload commits to GitHub
git pull origin main	                                Fetch and merge latest changes
git fetch origin	                                    Download remote changes without merging

# 4. Git Branch Commands
Branches allow multiple developers to work on different features independently.

Git Command	                                                    Use
git branch	                                            Show all local branches
git branch branch-name	                                Create a new branch
git checkout branch-name	                            Switch branch
git switch branch-name	                                Switch branch
git switch -c feature	                                Create and switch branch
git branch -d branch-name	                            Delete a merged branch
git branch -D branch-name	                            Force delete a branch
git merge branch-name	                                Merge another branch into current branch

# 6. Important Commands for Team Collaboration
Suppose you and another developer are working on the same React Product Management project.

Git Command	                                                      Use
git pull origin main	                                Get the latest code
git fetch origin	                                    Check remote updates
git push origin main	                                Upload your commits
git merge main	                                        Merge main into current branch
git diff main	                                        Compare current branch with main
git stash	                                            Temporarily save your changes
git stash pop	                                        Bring back saved changes