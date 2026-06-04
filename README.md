# Git Basics for Beginners 🚀

This repository contains essential Git commands and their quick descriptions to help you learn and practice Git and GitHub workflows easily.

---

## 1. Core Git Commands

*   `git init` - Initializes a new Git repository (turns a normal folder into a Git-tracked folder).
*   `git status` - Checks the current state of your repository (shows untracked files in **Red** and staged files in **Green**).
*   `git add <file-name>` - Moves your files from the Working Directory to the Staging Area (ready zone).
*   `git commit -m "Your Message"` - Permanently saves your staged changes into the version history as a secure snapshot.
*   `git log --oneline` - Displays a clean, simplified, one-line list of your entire commit history.

---

## 2. Simulating an Incident & Recovering Lost Code

### Step 1: Accidentally Deleting a Commit (The Incident)
If a student accidentally deletes or rolls back their last commit, use this command to simulate the loss:
*   `git reset --hard HEAD~1` *(This completely removes the latest commit from the log history)*.

### Step 2: Restoring the Deleted Commit (The Recovery)
1. Open Git's internal safety diary that records every action performed in the terminal:
   `git reflog`
2. Look through the list to find your lost commit message and note its **7-character yellow Commit ID** (e.g., `d689b8d`).
3. Take the Git time-machine back to that specific commit point by running:
   `git reset --hard <YOUR-COMMIT-ID>`

---

## 3. Useful Terminal Shortcuts
*   `history` - Displays a numbered list of all the commands you have typed in the current terminal session.
*   `Up Arrow Key (↑)` - Pressing the up arrow on your keyboard cycles through your previously executed commands instantly.






*   `history` - Displays a numbered list of all the commands you have typed in the current terminal session.
*   `Up Arrow Key (↑)` - Pressing the up arrow on your keyboard cycles through your previously executed commands instantly.
*
