# Basic Setup

When writing quests for First Blood, GMs can input the Latex code `\elf` and a random elf will be generated and placed on the page for you.

Have a look through the monsters.tex file from *Adventures in Fenestra* and you'll see a list of available monsters.  Some randomize, others don't.

Monsters are made pseudo-random by taking variables from Latex, like the page number, the chapter, the last number used in the most recent list, and adding, subtracing, or otherwise messing with those numbers.  The result is that you can use the command `\humansoldier` for a bandit attack, for a mysterious sellsword, and for a different group of bandits, and each one could have different weapons, armour, and gold.

When making such random creatures, special attention must be paid to the bestiary.  Elves cannot be listed as having '50sp' in the bestiary just because they're on page 50, so you'll notice that listed monsters say that if the current chapter is the bestiary, the gold listed must be `2D6+4cp` or some other random amount the GM can roll at the time.


