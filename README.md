practice-repository

This is a practice repository that I made while learning about Git and GitHub. It’s my space to try out commands, make mistakes and understand how version control works.

🎯 Goals
Understand what version control is and why it’s useful
Learn the basic Git commands
Connect a local project to a remote repository on GitHub
Get comfortable with branches, merges and pull requests
🧠 Git vs GitHub
Git	GitHub
A version control system	A platform that hosts Git repositories
Runs on your computer	Runs online
Tracks changes in your files	Helps you share code and collaborate
🔄 Basic Workflow
Working Directory  →  Staging Area  →  Local Repository  →  GitHub
                   git add          git commit           git push
📌 Useful Commands
Setup
bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
Starting a repository
Command	Use
git init	Create a new repository in the current folder
git clone <url>	Copy a remote repository to your computer
Saving changes
Command	Use
git status	Show changed, staged and untracked files
git add <file>	Stage a specific file
git add .	Stage changes in the current folder
git commit -m "message"	Save the staged changes with a message
git log --oneline	View a short commit history
git diff	See changes that aren’t staged yet
Branching and merging
Command	Use
git branch	List branches
git switch -c <name>	Create a new branch and switch to it
git switch <name>	Switch to an existing branch
git merge <name>	Merge a branch into the current one
Working with GitHub
Command	Use
git remote add origin <url>	Link your local repository to GitHub
git push -u origin main	Upload the main branch for the first time
git pull	Download and merge the latest changes
🚀 Try It Yourself
Clone this repository:
bash
git clone https://github.com/<your-username>/practice-repository.git
Move into the folder:
bash
cd practice-repository
Create a new branch:
bash
git switch -c my-practice
Edit a file, then stage and commit it:
bash
git add .
git commit -m "Practise my first commit"
📝 Note

This repository is for learning purposes only, so expect experiments and small test changes.
