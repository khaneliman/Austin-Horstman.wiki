    res = !git reset --hard #reset working directory discarding/removing all files
    done = !git push origin HEAD #pushes current branch
    lg = !git log --pretty=format:\"%C(magenta)%h%Creset -%C(red)%d%Creset %s %C(dim green)(%cr) [%an]\" --abbrev-commit -30 #pretty formatted git log
    co = checkout
    ec = config --global -e
    up = !git pull --rebase --prune $@ && git submodule update --init --recursive #sync and cleanup with remote
    cob = checkout -b
    cm = !git add -A && git commit -m
    save = !git add -A && git commit -m 'SAVEPOINT' #creates a savepoint commit
    wip = !git add -u && git commit -m "WIP" #creates a wip commit
    undo = reset HEAD~1 --mixed #go back a single commit
    amend = commit -a --amend #modify current commit
    wipe = !git add -A && git commit -qm 'WIPE SAVEPOINT' && git reset HEAD~1 --hard #create a silent savepoint commit and reset back a commit
    bclean = "!f() { DEFAULT=$(git default); git branch --merged ${1-$DEFAULT} | grep -v " ${1-$DEFAULT}$" | xargs git branch -d; }; f"
    bdone = "!f() { DEFAULT=$(git default); git checkout ${1-$DEFAULT} && git up && git bclean ${1-$DEFAULT}; }; f"
    dad = !curl https://icanhazdadjoke.com/ && echo #random dad joke if typo on git add
    bnch = rev-parse --abbrev-ref HEAD #display current branch
 
    #pull only the current branch and dont update refs of all remotes
    pullhead = "!f() { \
        local b=${1:-$(git rev-parse --abbrev-ref HEAD)}; \
        git pull origin $b; \
    }; f"
 
    #blow up local branch and repull from remote
    smash = "!f() { \
        local b=${1:-$(git rev-parse --abbrev-ref HEAD)}; \
        echo 'Are you sure you want to run this? It will delete your current '$b'.'; \
        read -p 'Enter to continue, ctrl-C to quit: ' response; \
        git checkout master; \
        git branch -D $b; \
        git fetch origin $b; \
        git checkout $b; \
    }; f"
 
    #rebase current branch off master
    rbm = "!f() { \
        local b=${1:-$(git rev-parse --abbrev-ref HEAD)}; \
        echo 'Are you sure you want to run this? It will delete your current '$b'.'; \
        read -p 'Enter to continue, ctrl-C to quit: ' response; \
        git checkout master; \
        git pull origin master; \
        git checkout $b; \
        git rebase master; \
    }; f"
 
    #rebase current branch off develop
    rbd = "!f() { \
        local b=${1:-$(git rev-parse --abbrev-ref HEAD)}; \
        echo 'Are you sure you want to run this? It will delete your current '$b'.'; \
        read -p 'Enter to continue, ctrl-C to quit: ' response; \
        git checkout develop; \
        git pull origin develop; \
        git checkout $b; \
        git rebase develop; \
    }; f"`