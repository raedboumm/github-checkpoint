# 🚀 Learn Git – Basic Commands Practice

This mini project covers the essential Git workflow: creating files, tracking changes, committing, and setting global configurations.

---

## ✅ Steps I Completed

- 📁 Created a folder called `learn_git` and moved into it  
- 🆕 Created `third.txt` and initialized a Git repository  
- ➕ Added the file to staging and committed: **"adding third.txt"**  
- 🆕 Created `fourth.txt`, added, and committed it  
- 🗑️ Deleted `third.txt`, staged the change, and committed: **"removing third.txt"**  
- 📜 Viewed commit history using `git log`  
- ⚙️ Set global config: `git config --global core.pager cat`  
- 📋 Listed global Git settings using `git config --global --list`

---

## 💻 Useful Commands

```bash
mkdir learn_git && cd learn_git
git init
touch third.txt
git add third.txt
git commit -m "adding third.txt"
git log --oneline
touch fourth.txt
git add fourth.txt
git commit -m "adding fourth.txt"
rm third.txt
git add .
git commit -m "removing third.txt"
git config --global core.pager cat
git config --global --list
