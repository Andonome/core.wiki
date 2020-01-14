# Generating Characters
 
When writing RPGs adventures, you'll find yourself in need of NPCs.
In ye olden days of OpenOffice, I used to copy an existing creature, change the Attributes, dutifully work out the HP (6 + Strength Bonus), then work out the XP based on the derived stats, such as HP.
Each piece of this puzzle was rather simple, but a given character could take 5 minutes of focus, so writing adventures became quickly tedious.

With Latex, things are different.
Let's say you want a farmer.  You write down the following:

```

\npc{Bob the Farmer}

\newcommand{\humantrader}{
\person{1}% STRENGTH
{0}% DEXTERITY 
{0}% SPEED
{{0}% INTELLIGENCE
{-1}% WITS
{0}}% CHARISMA
{0}% DR
{0}% COMBAT
{Beast Ken 1, Crafts 2}% SKILLS
{\Dagger 3 cp in a purse}% EQUIPMENT
{}
}

```

Latex will then generate a full character sheet.
It will work out the HP as (6 + Strength Bonus) 7, and write down '7 HP'.
It will then work out the TN to hit the farmer as (7 + Dexterity bonus) 'TN 7'.
After it's done all this, it will then work out the XP value of the NPC by looking at the HP, TN, Damage, and so on.

## Monsters

Monsters are given in a similar way to people.
Note that knacks are given as a proper Latex command, because they can adjust stats.

```

\animal{2}% STRENGTH
{-1}% DEXTERITY 
{3}% SPEED
{0}% WITS
{2}% DR
{2}% AGGRESSION
{Stealth 2, Tactics 2, \knacks{\firststrike , \adrenalinesurge , \perfectsneakattack}}% SKILLS
{}% ABILITIES
{}
}


```

# Headings

NPCs labelled `\npc{\F}{Alice}` will get a heading - "(F) **Alice**".

NPCs come with a brief note about the type of NPC they are.
Currently there are symbols for Male, Female, Groups, Undead, and Nura.

| Syntax | Symbol |
|:---:|:----:|
| \\M | Male |
| \\F | Female |
| \\G | Group |
| \\U | Undead |
| \\N | Nura |

More interesting NPCs can get a heading which looks like this:

---

(M) **Charlie**

Personality: Shy

Mannerisms: Scratches head

---

You can place these headers into Latex by writing:

`\NPC{\M}{Charlie}{Shy}{Scratches head}`

# Random Monsters

Latex's ability to generate a full NPC entry from a list of numbers has been a great time saver, but that's not the end of the tricks.
A lot of the time a story will demand some elf, dragon, bandit, or whatever, but not a *particular* elf.
These situations threaten to once again make adventure writing boring.
You don't much care if the bandits have a Strength of +1 or +2.
Nothing depends upon it, and you can't really tell the outcome of that decision anyway.
At this point a revelation struck me - I could just tell Latex that when I write `\bandit`, I want it to produce a bandit character.

However, the problem with that random bandit was that in time, all bandits would look alike.
They would all have +1 Combat, all have shortswords, and all carry 38cp.
Obviously, this is quite distasteful.

The next idea was to make random characters.
Elves would have a random Strength Bonus between -3 and +1.
Bandits would have a 50/50 chance of having a short sword or long sword.
However, a random number would threaten to push information over the edge of a page during one Latex compile, but not on the next, damaging the table of contents, and wrecking the glossary.

The final solution was to use pseudo-random characters.
The 'random' numbers they use are pulled from environmental variables, such as page numbers, or whether or not the current chapter is an even number.
This means that you can compile the document 100 times and get the same character on the page each time, but every time you add a `\dragon`, you will get a brand new dragon.

Have a look through the monsters.tex file from *Adventures in Fenestra* and you'll see a list of available monsters.  Some randomize, others don't.

## The Bestiary Exception

When making such random creatures, special attention must be paid to the bestiary.  Elves cannot be listed as having '50sp' in the bestiary just because they're on page 50, so you'll notice that listed monsters say that if the current chapter is the bestiary, the gold listed must be `2D6+4cp` or some other random amount the GM can roll at the time.

`\ifnumcomp{\thechapter}{=}{\value{bestiarychapter}}{3D6sp worth of jewellery}{\thepage sp}`

