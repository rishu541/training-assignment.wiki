# Topics

## [Git](https://git-scm.com) and [Github](https://github.com)

### **Configuration**

- Git configuration contains necessary information to work on git VCS it contains rules and defaut parameters for a lots of things like `username, email, defaultbranch, LFS filters` and many more.

**git-config**

- It contain configurations from different scopes `system, global, local, worktree`. Each scope has its own configuration to works on.
  We can set/add/unset confiuration using `git-config` command :

```js
// command to set global username
git config --global user.name "rishu541"
// command to change the default branch
git config --global init.defaultbranch "main"
```

Similary a lots of options are available to use with `git config` : [Click Here](https://git-scm.com/docs/git-config#OPTIONS)

> NOTE : We can also create your own git config [dotfile](https://www.freecodecamp.org/news/dotfiles-what-is-a-dot-file-and-how-to-create-it-in-mac-and-linux/) for personalized configs.

### **Repository**

Repository or repo is a kind of a bucket which maintains versions of same file user can move through these different versions.
There are two ways to create a repository

- Create New Repo

  We can create a empty repo using `git init` command in any directory

  Example [Click Here](https://git-scm.com/docs/git-init#_examples)

- Clone a Repo

  We can also clone or copy a existing repo using ` git clone [repo URL]`

  Example [Click Here](https://git-scm.com/docs/git-clone#_examples)

### **Commit**

Commit is used to reflect changes in the repo. There are severals ways to specific the files that are going to change.

- using `git-add`
- using `git-rm`
- using arguments to `commit` command (git only gonna change the mentioned files).

**Example**

```
git commit -a -m "My first commit"
```

### **Stages of a file**

Every file in a repository stays in any of three stages before being under going git those three stages are:

1. Untracked
2. Tracked
3. Commited

to know the current stage of any file we use `git status` command file name

**Example:**

```js
//stage of given file name
git status filename
//stage of entire directory
git status .
```

1. **Untracked**

    Untracked stage means git has no idea about the file in the directory we have to add that file or directory inside the repo.

2. **Staged**

    Git has a staging area where are all the file being tracked and maintained.
    A file is only gets commited if it is staged. To stage a file `git add` command is used

    Example

    ```js
        // stage the complete directory
        git add .
        // stage the specific file
        git add [filename]
    ```

3. **Commited**

   The final stage is to commit all the changes that we have done git creates a log with and maintains a log for all the changes.
   To commit a change we use `git commit` command

    Example

    ```js
    //commit all the staged files
    git commit -m "Commited"
    //commit file that is mentioned
    ```

### **.gitignore**

It is dotfile which trackes all the file types (patterns) which we have to exclude from untracking.
Basically it contains all the files which are meant to be ignored by the developers across the different versions of the repository.

What is meant to be inside the `.gitignore` file ?

1. Patterns or files that all developers want to exclude to get cloned.

   Example : `nodeModules` folder

2. Patterns are specific to a particular repository which contains some sensitive information of repository.

   Example : `.env files` which usually contains key and access tokens.

3. Patterns and files which users want to ignore in all the situations.

   Example : `.vscode` directory which contains settings related to vs code editor.

   Example of a .gitignore file

   ```
   *.txt
   *.env
   *.vscode
   nodmodules
   ```

### **Diffing**

Diffing basically show difference between commits, indexes, branches, it is used to avoid conflicts and visually see the changes two vesions of file or directory.

- `git diff` is used to check difference betweent the two datasets like files, branches, indexes.

```js
// display diff between file
git diff [filename]
//display diff between branches
git diff [branch1] [branch2]
```

### **Branching**

git branch is a separate version of the main repository. Branching is used to create another version and to avoid unstable code to get merged into the main branch.

`git branch` command lets to create, rename, list and delete branches.
**Example**

```js
// creates a branch
git branch [branchname]
//rename a branch
git branch -m [oldname] [newname]
//or checkout branch first
git branch -m [newname]
//safely deletes a branch
git branch -d [branchname]
//deletes a branch
git branch -D [branchname]
//switchs the current branch
git checkout [branchname]
```

### **Log command**

Git log command displays all the commits that are reachable by the following parent branch. The output is given in reverse chronological order by default.

`git log` command lets to view the commit logs.

**Example**

```js
//logs all the commits
git log
//logs reachable by commits
git log [commit1]..[commit2]

```

### **Reset and Revert**

1. **Reset**

   Reset is a complex tool for undoing changes. Unlike the checkout command its moves both `HEAD` and `Main` to the commit mentioned.

   There are three tree in git on which mainly the git reset works.

   1. The Working Tree
   2. Staging Index
   3. Commit History

   For each tree there are three different command options to add with `git-reset` to reset the commits.
   ![](<https://wac-cdn.atlassian.com/dam/jcr:7fb4b5f7-a2cd-4cb7-9a32-456202499922/03%20(8).svg?cdnVersion=716>)

2. **Revert**

   Revert is kind of _undo_ in git. Instead of removing the commit from the commit history. It creates a new commit with invert changes created by the old commit.

   **Example**

   ```js
   //reverts the commit
   git revert [commit]
   ```

### **Cherry Pick**

Git Cherry Pick is a powerful command it picks commit by reference and append it to current working `HEAD`. It is kind of undoing the change.

**Example of cherry pick**

```ruby
a - b - c - d   Main
         \
           e - f - g Feature


   $ git checkout main

   $ git cherry-pick e

   a - b - c - d - e   Main
         \
           e - f - g Feature
```

### **Merge conflicts**

Merge conflicts is occurs when two people have changed the same line sof code in the code base. Git tries to figure out how to automatically intregate new changes,if it fails conflict occurs.

A merge can enter into conflict only into two points:

1.  At the start of merge
    When there are pending changes in working directory or in staging area of the current project,then conflict occurs this confict can be solved by either commiting or stash all the changes.
2.  Git fails during the merge
   A failure during the merge means a conflict between the local branch and the branch getting merged. This conflict can be solved by understanding the conflict by developers.
### **Stashing**
Stash is place where you can switch context between the files. Git stash saves local modifications away and reverts the working directory to match the current commit.

Stash come into picture when we have to switch between different context of code bases and do not want to create conflict.

There are different command available to with stash
**Example**
```js
 // to stash uncommited files
 git stash
 // to insert into stash
 git stash push
 // to re-apply stash
 git stash pop
 // to list stash file
 git stash list
 // to inspect stash file
 git stash show
```
### **Remote**
In git the remote is concerned with the remote repository. In remote repository everyone pushes their changes.

`git remote ` command use to create, view and delete connections with other repositories. 
Examples:
```js
//list the remote connection
 git remote -v
 //add remote connection
 git remote add [name] [url] 
 //remove remote connection
 git remote rn [name]
 //rename remote connection
 git remote rename [oldname] [newname]
```
### **Pull & Push**
1. **Pull** 

In git pull refers to fetch and download the changes from the remote repository to sync the local repository with remote.

   `git pull` internally uses `git fetch` and `git merge` command respectively i.e. first download all the commits changes and then merge remote refs and heads to local.
   Example:
   ```js
   //pull data from remote
   git pull
   ```
2. **Push**

In git push refers to upload or send local commits to remote repository. For pushing there must be remote repositoies which can be added using `git remote` command. While pushing to remote repositories one should ensure that all the changes done aligns with the remote repository. Git rejects push which is a non-fast-forward push.
Example:
```js
//push the specificed branch
git push [remote] [branch]
```
### **GitHub & GitLab**


### **Merge Request**
1. **Merge Request(MRs)** term is associated with GitLab. It is a way to check your code into a branch. When raising a merge request you can visualize and collabrate before it merge.

    > Whenever we are working on a collabrative project. We cannot direct make changes to main because someone 

   Merge request contains:
   - A description of the request
   - Code changes and inline code reviews.
   - Information about CI/CD pipelines.
   - A comment section for discussion threads.
   - The list of commits.

### **Pull Request**

### **Forking**
Forking is a feature of github and gitlab
