
    dad = !curl https://icanhazdadjoke.com/ && echo #random dad joke if typo on git add 
    b = rev-parse --abbrev-ref HEAD #display current branch
	
    a = add
    ac = !git add . && git commit -am
    ap = add -p

    c = commit --verbose
    ca = commit -a --verbose
    cam = commit -a -m
    m = commit --amend --verbose

    co = checkout 
    cob = checkout -b
    com = checkout master
    cod = checkout develop

    st = stash
    stl = stash list

    pushitgood = push -u origin --all

    d = diff
    ds = diff --stat
    dc = diff --cached

	res = !git reset --hard #reset working directory discarding/removing all files
	done = !git push origin HEAD #pushes current branch
	l = log --pretty=format:"%C(yellow)%h\\ %ad%Cred%d\\ %Creset%s%Cblue\\ [%cn]" --decorate --date=short # one-line log
	lg = !git log --pretty=format:\"%C(magenta)%h%Creset -%C(red)%d%Creset %s %C(dim green)(%cr) [%an]\" --abbrev-commit -30 #pretty formatted git log
        la = "!git config -l | grep alias | cut -c 7-" # list aliases
	# list branches sorted by last modified
        lb = "!git for-each-ref --sort='-authordate' --format='%(authordate)%09%(objectname:short)%09%(refname)' refs/heads | sed -e 's-refs/heads/--'"
	# history: This is pretty much the only way I look at my log. Aside from providing one-line logs,
	#          it also shows the branching in/out
	hist = log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short
	
	ec = config --global -e
	up = !git pull --rebase --prune $@ && git submodule update --init --recursive #sync and cleanup with remote
	
	cm = !git add -A && git commit -m
	save = !git add -A && git commit -m 'SAVEPOINT' #creates a savepoint commit
	wip = !git add -u && git commit -m "WIP" #creates a wip commit
	amend = commit -a --amend #modify current commit

	undo = reset HEAD~1 --mixed #go back a single commit
	wipe = !git add -A && git commit -qm 'WIPE SAVEPOINT' && git reset HEAD~1 --hard #create a silent savepoint commit and reset back a commit
	bclean = "!f() { DEFAULT=$(git default); git branch --merged ${1-$DEFAULT} | grep -v " ${1-$DEFAULT}$" | xargs git branch -d; }; f" 
	bdone = "!f() { DEFAULT=$(git default); git checkout ${1-$DEFAULT} && git up && git bclean ${1-$DEFAULT}; }; f"
	# branch delete: This checks out your local master branch and deletes all local branches
	#                that have already been merged to master
	brd = !sh -c \"git checkout master && git branch --merged | grep -v '\\*' | xargs -n 1 git branch -d\"

	# branch delete here: Deletes all local branches that have already been merged to the branch
	#                     that you're currently on
	brdhere = !sh -c \"git branch --merged | grep -v '\\*' | xargs -n 1 git branch -d\"

	pushitgood = push -u origin --all
	po = !echo 'Ah push it' && git push origin && echo 'PUSH IT REAL GOOD'
	rao = remote add origin
	mergetest = "!f(){ git merge --no-commit --no-ff \"$1\"; git merge --abort; echo \"Merge aborted\"; };f "

	ria = !git rebase -i 'git merge-base HEAD master'

	# forced pull: You have a local branch (e.g. for reviewing), but someone else did a forced push
	#              update on the remote branch. A regular git pull will fail, but this will just set
	#              the local branch to match the remote branch. BEWARE: this will overwrite any local
	#              commits you have made on this branch that haven't been pushed.
	pullf = !sh -c \"git reset --hard origin/$(git rev-parse --abbrev-ref HEAD)\"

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
	}; f"