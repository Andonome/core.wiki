If you want to make your own Side Quests, adventures, or whatever, it's pretty simple.

1. Make a new Git.
2. Add the 'preamble.tex' and 'monsters.tex' files.
3. Apply Gnu Public Licence.

Done.

Include the monsters.tex by putting `\include{monsters.tex}` at the head of your Latex main document.  That'll allow you to write `\humansoldier` and get a human solder printed on the page at just that point.  It saves loads of time when you're writing an adventure and you just need someone generic.

