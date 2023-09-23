# What is Git?

Git is a free and open-source distributed version control system

With Git, your team can develop multiple features at the same time and can merge changes when needed

# Layers in Git

When you work with Git, you will notice 3 layers in its architecture

1st Layer: Remote -> which represents the code in the remote repository on your Github/Gitlab/...

2nd Layer: Local Machine -> which represents the code in your computer after you clone from the remote repository

3rd Layer: Working Directory -> which represents the code you see and edit in VS Code

# Most simple flow to use Git

## Initialization

This is the initial step when you have not pulled code to your computer yet.

### Clone remote repo

Use `git clone <project_git_url>` to clone the code from Remote layer to Local layer (your computer)

For example, you can use `git clone https://github.com/ml2243/Amazech-frontend.git` to clone Amazech project to your machine

## Development cycle (using feature branch)

### 1. Create feature branch from `main`

You can do so in https://github.com/ml2243/Amazech-frontend/branches

Set source branch to `main` when creating a new branch

Then in your Working Directory, use `git fetch` and `git checkout <feature_branch_name>` to move to the branch and start making changes

### 2. After editing in VS Code

#### git add

After you edit files in your Working Directory, you can hit `git add .` to stage/confirm all new changes

#### git commit

Then hit `git commit -m <commit_message/note>` to add a new commit into **Local** layer

#### git push

Then use `git push` to push changes from **Local** layer to **Remote** branch (which is on Github)

### 3. Refresh feature branch

Imagine you are working on the same feature branch named `event-edit-flow` with another developer.

Then, that other developer makes his/her own changes and pushes to `event-edit-flow`.

These changes will not automatically appear in your Local version of branch `event-edit-flow`.

Thus, you need to do the following:

#### `git fetch` + `git pull`

If remote version of current branch has new changes that your local version does not have, you want to run `git fetch` to pull changes of all branches in Remote layer into Local layer.

Then, you call `git pull` to get all new changes that just appeared in Local layer into your Working Directory.

### 4. Pull request

After you finish your features, it's time to create a pull request (i.e. a request to merge feature branch into `main` branch)

You can do so at https://github.com/ml2243/Amazech-frontend/pulls

### 5. Solve merge conflicts

This step is necessary only when your feature changes conflict with the files in `main` branch (or whatever target branch you want to merge into)

If so, you need to go to your feature branch in Working Directory, then fix the conflicts by doing the following:

#### `git fetch` + `git merge`

For example, if you notice conflicts after creating a pull request for merging `event-edit-flow` into `main`

**Note**: Github will block you from merging if conflicts are not solved

Just go to your VS Code and checkout to `event-edit-flow` branch

Then use `git fetch` and `git merge origin/main`

Then, VS Code will show some conflicts. All you need to do is to fix those conflicts, commit, and push all the changes in the end

When it comes down to this, just ask Tu, and he will offer help