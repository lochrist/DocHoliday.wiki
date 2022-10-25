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
- `git difftool -d -b <branch name>

