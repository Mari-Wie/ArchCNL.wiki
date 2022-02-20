# Git:

## How to commit:

### Messages only in Englisch
`<type>: _<subject>_` (max. 50 chars)

`<description>` Explain why this chaged needed (max. 72 chars)

Example: **TICKET-1: Fix myClass**

        feat - new feature

        fix - bug fix

        refactor - refactoring

        style - formatting

        docs - chages to docs

        test - adding, refactor tests

        chore - updating grunt tasks etc.

    Example: **feat/TICKET-2/firstPart/1**

in Body: What, how, why

### Workflow of creating and merging a [feature branch](https://www.atlassian.com/de/git/tutorials/comparing-workflows/feature-branch-workflow):

`git pull` auf master

to get the latests changes

`git checkout -b <your_branch>`

create new branch select it to be the active one

**DO YOUR CHANGES**

`git commit`

 (ggf. mehrfach)

`git checkout master`

combined with the next line: get all new things on master

(`git stash` if needed)

`git pull`

`git checkout <your_branch>`

back to your own branch

`git rebase master`

put all changes on master BEFORE your changes

`git push` and MR open

This pushes to the remote