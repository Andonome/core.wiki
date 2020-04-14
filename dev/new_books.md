If you want to make your own Side Quests, adventures, or whatever, it's pretty simple.
Make a new git repo for your work, then:

> git subtree add -P config https://gitlab.com/bindrpg/config master

> cp config/LICENCE.md config/main.tex .

You can pull in remote changes to the configs with:

> git subtree -P config pull https://gitlab.com/bindrpg/config master
