This is a Knowledge base of snippets and shortcut to help your work as a Unity Developer (git, confluence and internal Unity tools)

## Git

- If you merge trunk in a branch and someone else pushes to it before you merge, you need to:
  - `git fetch -p`
  - `git merge <LATEST-COMMIT-SHA>`
  - `git commit -m "Merge latest changes"`
  - `git push`

- Worktree
In base repo folder:
  - `git worktree add ../path-to-new-worktree trunk`

- To list all commits directly one the branch ( not coming from merge ) since <hash> the git command line is :
  - `git log --oneline --no-merges --first-parent <hash>..HEAD`

Very useful for listing commits since last trunk PR.
- To rebase and force push:
  - `git rebase -i origin/base-branch`
  - `git push origin <your_branch_name> -f`

Diff against local branch
- `git difftool -d -b <branch name>`


## Build unity

- Build Debug with
    - `je`
- Build Release with
    - `jer`
- Build visual studio solution with
    - `jp`
- If building solutions gives errors, try
    - `./jam ProjectFiles -sUSE_JAM_BACKEND=1`
- Open visual studio solution with
    - `de`
- To build the Standalone player
    - `./jam WinPlayer -sCONFIG=debug|release`
- To build the bugreporter
    - `./jam bugreporter -sCONFIG=debug|release`
- To build old versions of Unity
    - `./jam Editor* -sCONFIG=debug|release  (*Editor or WinEditor)`

## Launching Unity
- Open the Unity hub
    - `unity`
- Open unity with a project
    - `unity -projectpath path/to/project`
- Open unity with a new project
    - `unity -createproject path/to/new/project`
- Open unity with a new project from a template
    - `unity -createproject path/to/new/project -cloneFromTemplate path/to/templat
- Open unity with a new project and no UPM cache
    - `UPM_NPM_CACHE_PATH=D:/Temp/npm UPM_CACHE_PATH=D:/Temp/upm unity -createproject path/to/new/project`
- Launch a dev Unity build like a build from the Hub
    - `D:\travail\unity\hub-installs\2022.1.0a12\Editor\Unity.exe -projectpath D:/travail/unity/projects/fogbugz/case-1367675 -useHub -hubIPC -cloudEnvironment production -hubSessionId YOUR_SESSION_ID -accessToken YOUR_ACCESS_TOKEN`