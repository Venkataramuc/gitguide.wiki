Welcome to the gitguide wiki!

    git init
    git add
    git commit -m "added new files"
    git commit -a -m "added new files" # add and commit
    git log
    git log -1 or -2 or -3
    git reflog
    git cat-file -p <commit hascode> # content of the hashcode or file
    git cat-file -t <commit hascode> # type of git object
    git count-objects
    git branch <branchname>
    git checkout <branchname> # HEAD will be pointed to <branchname>
    git branch  # to see the current branch
    git branch --all # to see the all the branches with in repo.
    git checkout <commitID> # HEAD is detached with branch and mapped with commitID.
    git rebase master #checkout new branch , perform some changes , commit after that rebase with master, never use rebase in master branch

    git tag -a <tagname> # it is annotated tag it captures authour and all commit details etc.
    git tag <tagname> # this is lightweigght tag this just capturesthe commited details
    git tag # to check the list of tags

    git show-ref # to show all the branch references
    git show-ref master # to show specific brnach references


    git push 
    git pull # when we trigger pull internally it will do git fetch and merge.
[Git.pdf](https://github.com/Venkataramuc/gitguide/files/3194810/Git.pdf)
