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
Diffing basically show difference between commits, indexes, branches, it is used to avoid conflicts.
