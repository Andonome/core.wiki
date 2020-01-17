# How to Fix My Screwups

When I started this project, I made the mistake of writing like this:

> This is the first sentence. And this is the second.

This confuses the hell out of git, and makes merges difficult.  I *should* have written:

> This is the first sentence.

> And this is the second.

This way, when you alter a sentence:

> And this is ~~the second~~ another.

... git will only change that one sentence, otherwise it's focussed on the whole line.


To fix this initial screwup, every time I edit a long paragraph full of sentences, the paragraph should be broken down into lines.  So when you find:

> Gnolls like broccoli.  However, it's very expensive and gnolls are poor.

You should modify it to look like this:

> Gnolls like chicken soup.

> However, it's very expensive and gnolls are poor.

# Hunting Wabits and Multicols

Mostly git merges work fine.  The main pain point is having an unnoticed `\begin{stuff}` without the `\end{stuff}`, or vice versa.

