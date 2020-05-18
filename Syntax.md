```
FUNCTIONS
    add(files)
        Stages files to be commited.
        Syntax: add("files")
        Use as many files as you want, separated by a space.
        Please make it a string.
        If you want to add all files, use "."

    commit(msg)
        Commits with a message.
        Syntax: commit("message")
        Currently pyGit does not support Authoring and other Weird Git Stuff.
        pyGit assumes that YOU are the author.
        If you want to add this functionality, either add it yourself and Pull Request your changes, or request it in the Issues section.

    push(remote, branch)
        Pushes local commits to remote server.
        Syntax: push(branch, remote)
        It will push all commits.
        Currently other args are not supported.

    pyGit()
        Small infotext

    stage(files)
        Same as add()
```