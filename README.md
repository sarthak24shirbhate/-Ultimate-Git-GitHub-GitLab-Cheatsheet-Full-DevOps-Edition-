# -Ultimate-Git-GitHub-GitLab-Cheatsheet-Full-DevOps-Edition-
A fast, clean, and complete Git/GitHub interview-ready cheatsheet — everything you need in one place.


🚀 Overview

This repository contains a single, powerful cheatsheet covering everything you need to know about Git, GitHub, GitLab, workflows, branching, version control, and DevOps-ready commands — all in simple, beginner-friendly English.

Perfect for:

Developers

DevOps Engineers

Students

Interview preparation

Quick daily revision

📌 Cheatsheet Contents
🧩 1. Git Basics
git init                 # Initialize a repository  
git clone <url>          # Clone a repo  
git status               # Check current file changes  
git add <file>           # Stage a file  
git add .                # Stage all changes  
git commit -m "msg"      # Commit changes  
git config --global user.name "Your Name"  
git config --global user.email "you@example.com"

🌿 2. Branching & Merging
git branch               # Show branches  
git branch <name>        # Create branch  
git checkout <branch>    # Switch branch  
git switch <branch>      # Modern switch  
git merge <branch>       # Merge branch  
git branch -d <name>     # Delete branch  
git branch -M main       # Rename to main  

🔁 3. Undo / Fix / Reset
git restore <file>                # Undo unstaged changes  
git restore --staged <file>       # Unstage a file  
git reset --hard                  # Full reset  
git reset HEAD~1                  # Undo last commit  
git commit --amend -m "msg"       # Edit commit message  

💾 4. Working With Remote
git remote -v                     # Show remotes  
git remote add origin <url>       # Add remote  
git push -u origin main           # First push  
git push                           # Push changes  
git pull                           # Get latest changes  
git fetch                          # Fetch without merging  

🧠 5. GitHub Essentials

SSH Setup

ssh-keygen -t ed25519  
cat ~/.ssh/id_ed25519.pub          # Add to GitHub  


Fork & Pull Request Flow

fork → clone → branch → commit → push → PR


GitHub Features

Issues

Pull Requests

Actions (CI/CD)

Wiki

Projects

Releases

🦊 6. GitLab Essentials

Same Git commands (GitLab uses Git backend)

GitLab CI with .gitlab-ci.yml

Auto DevOps pipelines

Merge Requests

Runners (shared or self-hosted)

🌐 7. Common Workflows
✔ Feature Branch Workflow
git checkout -b feature/login  
git add .  
git commit -m "Added login feature"  
git push  
open PR → review → merge  

✔ GitFlow Workflow

main

develop

feature/*

release/*

hotfix/*

🧪 8. Stashing
git stash            # Save dirty work  
git stash pop        # Restore and remove  
git stash list       # List stashes  

🛠️ 9. Useful DevOps Commands
git log --oneline --graph  
git diff  
git show <commit>  
git tag <tagname>  
git archive  

🧹 10. Cleanup Commands
git clean -f         # Remove untracked files  
git gc               # Optimize repository  

🔒 11. Security
git rm --cached <file>   # Remove tracked secrets  
git update-index --skip-worktree <file>  
Create .gitignore  

