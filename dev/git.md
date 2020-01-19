# Standard Workflow

I think my git workflow's pretty standard, but just to be explicit:

For minor corrections, I work on the `dev` branch.

For anything else, I make a branch, then from that branch:

> git merge dev

Sort out problems, then merge from `dev` to the branch.
If there are formatting problems, it doesn't matter.

## Master Merges

I clean the `dev` branch and make sure there are no formatting errors, such as wonky tables, or ugly whitespace cause by those tcolorboxes jumping about, then merge to master.
Once the push goes through the book's automatically compiled in the gitlab pipe.

# The Config Subtree

The config directory's a subtree, so:

1. No git commit should reference the `config` directory and others.
1. Attention should be taken to ensure changes there won't adversely affect other projects.

