**In this guide, we’ll show you how to reset your GitHub repository to an earlier commit so you can make changes and apply them as new commits. This is helpful if you need to revise or remove changes from an earlier commit.**

## Warning
A hard reset will remove all changes after the specified commit. This can affect other collaborators, so be careful when using this on a shared branch like main. It is better to start off using a personal branch when trying this out or communicating with your team before attempting to reset a shared branch.

## Steps
1. Clone the Repository (If You Haven't Already)
If you don’t have a local copy of your repository, clone it with:

`git clone your-repo-url`

`cd your-repo-name`

2. Check Your Commit History
Identify the commit to which you want to reset by viewing your commit history.


`git log --oneline`: 
Copy the hash of the commit you want to revert to (e.g., abc1234).

3. Hard Reset to the Desired Commit
To reset your local branch to the desired commit, use:

`git reset --hard commit-hash`:
Replace commit-hash with the hash of the commit you want, e.g.:

`git reset --hard abc1234`

This command will:

* Set the current branch’s HEAD to the specified commit.
* Discard all changes after this commit in your local repository.

4. Push the Reset Commit to GitHub
To update the remote branch on GitHub with your local reset, force push the changes:

`git push origin branch-name --force`
Replace branch-name with the name of the branch you’re resetting

Note: Forcing a push will overwrite the remote branch history, so be sure this is what you want.

5. Make Changes and Commit
After resetting, you’re free to make changes as needed. When ready, add and commit the changes:

`git add .`

`git commit -m "Your new commit message"`

6. Push the New Changes to GitHub
Once you’ve made and committed your changes, push them to GitHub:

`git push origin branch-name`

## Additional Tips
* Avoid force-pushing to main or master branches on shared repositories. It’s safer to create a new branch, reset, and work there.
* Backup your work or consult team members if you’re unsure about history rewriting.
* To undo a reset, you can check git reflog to recover the previous HEAD position.

## Conclusion

Using git reset --hard is a way to rework history. Use it carefully, especially in collaborative projects, and always verify that the reset commit is correct before pushing changes.







