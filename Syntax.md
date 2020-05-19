```
FUNCTIONS
    add(files)
        Stages files to be commited.
        Syntax: add("files")
        Use as many files as you want, separated by a space.
        Please make it a string.
        If you want to add all files, use "."

    allInOne(message, remote, branch)
        Adds all files -- with add(".") --, commits with user-given message, pulls from remote, pushes to remote.
        Basically an allinone. Really useful.
        Syntax: allInOne("commit message", "remote name", "remote branch name")
        Currently args are not supported.

    commit(msg)
        Commits with a message.
        Syntax: commit("message")
        Currently pyGit does not support Authoring and other Weird Git Stuff.
        pyGit assumes that YOU are the author.
        If you want to add this functionality, either add it yourself and Pull Request your changes, or request it in the Issues section.

    interactivity(DoIt)
        An interactive wrapper for pyGit

    pull(remote, branch)
        Pulls from remote server.
        Syntax: pull("remote", "branch")
        It will pull from the remote repository.
        Currently other args are not supported.

    push(remote, branch)
        Pushes local commits to remote server.
        Syntax: push("branch", "remote")
        It will push all commits.
        Currently other args are not supported.

    pyGit()
        Small infotext

    stage(files)
        Same as add()
```