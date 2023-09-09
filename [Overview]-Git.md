# What is Git?

Git is a free and open-source distributed version control system

With Git, your team can develop multiple features at the same time and can merge changes when needed

# What is the flow of Git?

![IMG_656F5E86C6C8-1](https://github.com/UTDallasEPICS/GDYO/assets/55064969/92740b9d-f5f7-4a85-96a3-6a997107b0b8)

When you work with Git, you will notice 3 layers in its architecture

1st Layer: Remote -> which represents the code in the remote repository on your Github/Gitlab/...

2nd Layer: Local Machine -> which represents the code in your computer after you clone from the remote repository

3rd Layer: Working Directory -> which represents the code you see and edit in VS Code

Here is the most simple flow to use Git:

## 1. Clone remote repo

Use `git clone <project_git_url>` to clone the code from Remote layer to Local layer (your computer)

For example, you can use `git clone https://github.com/UTDallasEPICS/GDYO.git` to clone GDYO project to your machine

## 2. Commit changes after editing in VS Code

After you edit files in your Working Directory, you can hit `git add .` to stage/confirm all new changes

Then hit `git commit -m <commit_message/note>` to add a new commit into Local layer

## 3. Push new commits to remote repo

To actually push your changes to the remote repo after you commit, you need to explicitly call `git push`

## ?. Special steps

### `git fetch` + `git pull`

If remote version of current branch has new changes that your local branch does not have, you might want to run `git fetch` to pull changes of all branches in Remote layer into Local layer

Then, you call `git pull` to get all new changes of the current local branch into your Working Directory.

### `git fetch` + `git merge`

Imagine you are working on branch `feature-1` and want to push your changes into branch `main`. You notice there are conflicts that block you from merging

To solve this, you need to be on branch `feature-1` in your Working Directory. Then, use `git fetch` and `git merge <other_branch>`

For example, in this case, you can do something like:

```
git fetch
git merge origin/main
```

Then, VS Code will show some conflicts. All you need to do is to fix those conflicts, commit, and push all the changes in the end