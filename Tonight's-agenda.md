## Why version control.
- Git Encourages Modularization.
- Git Encourages Creativity and Experimentation.
- Git Allows You to Undo Your Mistakes. 
- Git Makes Your Progress Clear.
- You Can Work Offline.
- Never Lose Data Ever Again.

> "Code doesn’t exist unless it’s checked into a version control system. Use version control for everything you do. Any version control, SVN, Git, even CVS, master it and use it."


## A conversation about Trunk. (aka master)
- WP core: Large trunk-based development project

## A conversation about parallel processing
- How can we get things done as easily as possible? Give it to two people that aren't me! :laughing: 
- Client and Development team: how to manage code being deployed by two people

## A conversation about branches and merging.
https://guides.github.com/activities/hello-world/
https://www.slideshare.net/MatthewKLiu/git-branch-management

## Using forks/branches in practice.
- It's best to understand the rules of each repo/team and follow it
- Owning a repo (or having push access) is different than forked projects
  - "Forked" projects don't always end up getting merged in as well

### Naming branches.
suggested:
`wip/`
`feat/`
`bug/`
`junk/`

optional:
`docs/`
`test/`
`ci/`

## Opening Issues.
This counts as contribution!

## Licenses/transparency.
Should I? (You might have to.)

## Pull requests.
Should I? (You always should!)

## Merge conflicts.
Should I? (You can't _not_!)

## Pages.
Should I? (Probably)

## A little bit of code 
(how to clone a repo, what are some of the typical syntax words, etc.)

## Remotes
Origin is for superhero stories. Name your codebases.

Name your remotes smartly:
- `git push github master`

### Git-to-deploy: Pantheon, WPEngine, etc.
Keep your data and code separate:
https://github.com/pantheon-systems/wordpress-at-scale/blob/master/_pages/development-and-workflow.md

Name your remotes even cleverer:
- `git push staging master` and `git push prod master` etc.

## Where to go from here
https://sethrobertson.github.io/GitFixUm/fixup.html#unpushed
https://help.github.com/articles/connecting-to-github-with-ssh/
https://wpengine.com/git/
https://pantheon.io/docs/git/
...and so on. Bonus points: CI integrations.

