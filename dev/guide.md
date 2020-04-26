# Generating Characters
 
When writing RPGs adventures, you'll find yourself in need of NPCs.
In ye olden days of OpenOffice, you had to copy an existing creature, change the Attributes, dutifully work out the HP (6 + Strength Bonus), then work out the XP based on the derived stats, such as HP.
Each piece of this puzzle was rather simple, but a given character could take 5 minutes of focus, so writing adventures would become tedious quickly.

With Latex, things are different.
Let's say you want a farmer.  You write down the following:

```

\npc{\M}{Bob the Farmer}

\person{1}% STRENGTH
{0}% DEXTERITY 
{0}% SPEED
{{0}% INTELLIGENCE
{-1}% WITS
{0}}% CHARISMA
{0}% DR
{0}% COMBAT
{Beast Ken 1, Crafts 2}% SKILLS
{\Dagger, 3 cp in a purse}% EQUIPMENT
{}

```

Latex will then generate a full character sheet.
It will work out the HP as (6 + Strength Bonus) 7, and write down '7 HP'.
It will then work out the TN to hit the farmer as (7 + Dexterity bonus) 'TN 7'.
After it's done all this, it will then work out the XP value of the NPC by looking at the HP, TN, Damage, and so on.

## Monsters

Monsters are given in a similar way to people.
Note that knacks are given as a proper Latex command, because they can adjust stats.

```

\animal{\C}{2}% STRENGTH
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

### Headings

NPCs labelled `\npc{\F}{Alice}` will get a heading - "(F) **Alice**".

NPCs come with a brief note about the type of NPC they are.
Currently there are symbols for Male, Female, Groups, Undead, and Nura.

| Syntax | Symbol   |
|:------:|:--------:|
| \\M    | Male     |
| \\F    | Female   |
| \\E    | Sentient |
| \\G    | Group    |
| \\U    | Undead   |
| \\N    | Nura     |

More interesting NPCs can get a heading which looks like this:

---

(M) **Charlie**

Personality: Shy

Mannerisms: Scratches head

---

You can place these headers into Latex by writing:

`\NPC{\M}{Charlie}{Shy}{Scratches head}`

## Premade Monsters

### Creatures

- \\auroch
- \\basilisk
- \\bear
- \\boar
- \\chitincrawler
- \\dragon
- \\griffin
- \\jelly
- \\mouthdigger
- \\umberhulk
- \\wolf
- \\woodspy

### People

- \\dryad
- \\dwarvensoldier
- \\dwarventrader
- \\dwarvenrunemaster
- \\elf
- \\elvenenchanter
- \\gnomishillusionist
- \\humanfarmer
- \\humanmaid
- \\humantrader
- \\humandiplomat
- \\humanpriest
- \\humansoldier
- \\humanarcher
- \\humanthief
- \\humanalchemist
- \\gnollhunter
- \\gnollshaman

### Nura

- \\nuracat
- \\nuracrab
- \\nurahorse
- \\nuraslug
- \\nuraspider
- \\nurawolf
- \\goblin
- \\deepgoblin
- \\goblinnuramancer
- \\hobgoblin
- \\deephobgoblin
- \\ogre

### Undead

- \\ghast
- \\demilich
- \\lich

## The Bestiary Exception

When making such random creatures, special attention must be paid to the bestiary.  Elves cannot be listed as having '50sp' in the bestiary just because they're on page 50, so you'll notice that listed monsters say that if the current chapter is the bestiary, the gold listed must be `2D6+4cp` or some other random amount the GM can roll at the time.

`\ifnumcomp{\thechapter}{=}{\value{bestiarychapter}}{3D6sp worth of jewellery}{\thepage sp}`

# Side Quests

Sidequests take the place of a `\subsection`.

To start a Side Quest area called 'Desert', start the chapter with:

> \\renewcommand{\sqarea}{Desert}

These areas have to be only one word.

After the `\section{Encounters}`, place a Side Quest table of contents:

> \\sqtoc

To start a Side Quest called `Random Quest`:

> \\sidequest{Random Quest}

For a Side Quest part called 'Random Dragon', use the command `sqpart`, and put in a description of the Side Quest:

> \\sqpart{Desert}{Random Dragon}{The characters get a stern lecture from a random dragon}

This Side Quest part will act as a 'subsubsection'.

A Side Quest part takes place in the area it starts by default.
If one needs to skip to a new area, declare it as normal:

> \\sqpart{City}{The Dragon's Smile}{The dragon takes a human form to speak with the characters in town}

However, in order to make the heading work, that original Side Quest header will have to be adjusted to it includes the 'City'.

> \\startcontents[City]
> \\sidequest{Random Quest}
> \\stopcontents[City]

# Encounters

To make an encounter table, use the 'encounters' environment.
It takes on argument - the name of the area.  After, two areas have to be specified.

An encounter table for Neverland with the areas 'Coast' and 'Forest' might look like this:

```
 \begin{encounters}{Neverland}

         Coast & Forest & Result \\\hline
         \li & Mermaids. \\
         \li & Fairy. \\
         \li \lii Pirates. \\
         \li \lii Lost boys. \\
         & \lii Indians. \\

 \end{encounters}
```

Listed items on the first column get a `\li` marker (which corresponds to the 'Coast' region here)..
List items in the second column get a `\lii` entry (corresponding to the 'Forest' region).

List items not appearing in a region should get a simple '\&'.

The output will produce a table like this:

| Coast | Forest | Result   |
|:------|:-------|:---------|
| 18    |        | Mermaids |
| 17    |        | Fairy    |
| 16    |   18   | Pirates  |
| 15    |   17   | Lost boys|
|       |   16   | Indians  |

The top entry in the list will start at 18, and count down each time a new list item appears.

## Locations

Encounters are often tied to locations, which have maps.

To make an entry in a map, you can use the `\mapentry` command, which makes a 'subsubsection' with a number.

At the start of the section, reset the `list` counter to 0 so the `\mapentry` command can begin counting up.

> \setcounter{list}{0}

To make a map entry called 'The Port Cullis', you would use:

> \mapentry{The Port Cullis}

This would then produce the output:

> (1) The Port Cullis

Each new map entry increases the number by 1.
Numbers should be placed on the map once the \\mapentry commands are complete.
