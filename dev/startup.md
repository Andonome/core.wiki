If you want to join, but you're not sure how to get started:

# Installing

## Linux

### Arch Linux

> sudo pacman -S texlive-most inkscape git

> git clone git@gitlab.com:bindrpg/core.git

<!--
I can't figure out how to get pifonts working on Void Linux.  Gimme a shout if you can.
-->

### Debian

> sudo apt install texlive-full inkscape git

> git clone git@gitlab.com:bindrpg/core.git

## Windows

+ Install [MiKTeX](https://miktex.org/download) to work with LaTeX.
  * Run it as admin, so it can auto-install packages.
+ Install [Inkscape](https://inkscape.org/release/1.0.1/windows/) if you're downloading anything but the core book.
+ Download [git](https://git-scm.com/)
   * Choose "openssh"
   * Choose vim if you want to be an adult.

> git clone git@github.com:Andonome/bindrpg.git

# Learning Git

If you modify a weapon and someone else adds a spell, nobody wants to deal with merging those two ideas together.  Git puts your changes together for you.

If you have an idea, but you want to show it to someone before committing to it, git lets you make a copy of the project, then give someone your copy and your new ideas.  They can then make changes before putting it into the book.

Git gives you a lot of toys, but beginners will only need a few:

Make a new branch to play with called 'new'.

> git switch -c new

You can mess around here, making the changes you want.

Tell git you've made changes:

> git add -A

Explain what you did in a few words, e.g. `add new aldaron spell`.

> git commit

Push your changes to gitlab, so everyone sees them.

> git push origin new

Remember you are pushing your own branch, so replace 'new' with whatever name you gave your branch.

# Queen's English, Old Boy

BIND is written in British English, or at least it should be.
On occasion I may accidentally slip some covert Scotticisms in.
I won't pull anyone up about their divergent spelling, but I may unthinkingly correct it.
