If you want to make your own Side Quests, adventures, or whatever, it's pretty simple.
Make a new git repo for your work, then:

> git subtree add -P config https://gitlab.com/bindrpg/config master

> cp config/LICENCE.md config/main.tex .

You can pull in remote changes to the configs with:

> git subtree -P config pull https://gitlab.com/bindrpg/config master

## Referencing External Books

If you want to reference an external book, such as the core book, add this command:

> \externalRefrent{core}

The name of the project should be the default git name, so the core book is 'core', and 'Adventures in Fenestra' is 'aif'.

After this, you can write:

> See the core book, \autoref{fate_points} for Fate Points.

...and that reference to the core book will be made automatically.
