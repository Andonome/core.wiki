# Standard Workflow

I think my git workflow's pretty standard, but just to be explicit:

For minor corrections, I work on the `dev` branch.

For anything else, I make a branch, then from that branch:

> git merge dev

Sort out problems, then merge from `dev` to the branch.
If there are formatting problems, it doesn't matter.

Every so often I pretend I'll do spelling corrections on its own branch, but in practice I just do them as I go, and lump them in with other commits.

## Text Only

Nothing is to go into the repo except text.
All images should be svg, as it's parsed as text.

## Master Merges

I clean the `dev` branch and make sure there are no formatting errors, such as wonky tables, or ugly whitespace cause by those tcolorboxes jumping about, then merge to master.
Once the push goes through the book's automatically compiled in the gitlab pipe.

A few things to check are:

- Display the book two-pages at a time, and flip through every page to check quickly.
- Page numbers should be in the correct place for a printable book.
- Make sure `makeindex main.idx` and `makeglossaries main` have completed.
- Search the pdf for the string `??`, which shows a missing page reference.

## The Config Subtree

The config directory's a subtree, so:

1. No git commit should reference the `config` directory and others.
1. Attention should be taken to ensure changes there won't adversely affect other projects.

# Openness

It's a small project, so I'll just make everyone a maintainer with full access to everything.
So you can push to the master branch, but also don't do that unless you know what you're doing.
If you're unsure, just make a branch and work there.
I'll sort any mistakes out.

