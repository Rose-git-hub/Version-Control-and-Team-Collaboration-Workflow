# Version Control and Team Collaboration Workflow (Project Two)

This repository documents an end-to-end Git, GitHub, Infrastructure-as-Code (IaC), and Application Security workflow executed on an AWS Ubuntu EC2 instance.

---

## Project Workflow Steps

### 1. Install Git on Ubuntu EC2 & Configure Identity
```bash
sudo apt update && sudo apt install -y git
git config --global user.name "Rose"
git config --global user.email "your_email@example.com"
```

### 2. Create an SSH Key & Add It to GitHub
```bash
ssh-keygen -t ed25519 -C "Rose-git-hub"
eval "\$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
# Copy the output and add it under GitHub -> Settings -> SSH and GPG keys
ssh -T git@github.com
```

### 3. Create Repository, Clone via SSH, Commit & Push
```bash
git clone git@github.com:Rose-git-hub/Version-Control-and-Team-Collaboration-Workflow.git
cd Version-Control-and-Team-Collaboration-Workflow
git add README.md .gitignore
git commit -m "chore: initialize repository with README and .gitignore"
git push -u origin main
```

### 4. Create `develop` & `feature` Branches and Open a Pull Request
```bash
git checkout -b develop
git push -u origin develop
git checkout -b feature/workflow-guide
# Make changes, then commit and push:
git add .
git commit -m "docs: add workflow documentation"
git push -u origin feature/workflow-guide
# Open a Pull Request on GitHub merging feature/workflow-guide -> develop
```

### 5. Protect the `main` Branch on GitHub
1. Navigate to **Settings -> Branches -> Add branch protection rule**.
2. Set the branch name pattern to `main`.
3. Enable **Require a pull request before merging** and set **Required approvals** to `1`.
4. Save changes so direct pushes to `main` are blocked.

### 6. Create and Resolve a Merge Conflict
```bash
# Edit the same line of team.txt differently on two branches, then merge:
git checkout feature/update-lead-b
git merge feature/update-lead-a
# Edit team.txt to remove <<<<<<<, =======, and >>>>>>> markers, then complete the merge:
git add team.txt
git commit -m "fix: resolve merge conflict in team.txt"
git push
```

### 7. Safely Undo a Bad Commit with `git revert` & Inspect History
```bash
git revert --no-edit HEAD
git log --oneline --graph --decorate -n 6
git push
```

### 8. Infrastructure Scanning with Checkov
```bash
# Scan Terraform and GitHub Actions files locally or via GitHub Actions:
checkov -d .
# Remediate flagged findings (e.g., adding top-level read permissions CKV2_GHA_1 and S3 encryption/versioning)
```

### 9. Application & Dependency Scanning with Aikido Security
1. Connected the GitHub repository to **Aikido Security** via the read-only GitHub App.
2. Generated a pinned Python lockfile (`requirements.lock`) for accurate dependency scanning.
3. Scanned application code (`app.py`), dependencies (`requirements.txt` / `requirements.lock`), and secrets, then remediated or documented findings.
