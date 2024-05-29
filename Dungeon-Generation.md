# Shuffle Friendly Game Design

https://www.youtube.com/watch?v=3vSCncV5hkI

If you can't make the random map layout more interesting, make the things in the rooms more interesting.

* Design **tools**, **obstacles**, and **filters**
* With different **effects**, **constraints**, and **freedoms**
* That **relate closely** to what gets **shuffled** when a level is generation
* Then your levels can be boring **trash**

## Tools

Things the player use to accomplish their objective. In Heat Signature, there are no innate abilities, so tools are everything.

A teleporter for instance has
* A freedom to get somewhere you can't normally get to
* Constrained by range
BUT it's boring and doesn't interact with the rest of the level

So to improve it:
* Sidewinder: Click anywhere within range, and teleport only if there's a path you could have walked. 
Constrained by pathing but bypasses time and detection
* Swapper: Swaps you with an enemy. Very dynamic because guards spawn differently and move throughout the playthrough.
Constrained by guard positions but bypasses time, pathing, and line of sight.
* Visitor: Basically unlimited, but will only take you there for 3 seconds.
Constrained by time but bypasses pathing and line of sight.

## Obstacles
Enemies are the obvious one?

Enemy trait examples:
* Heat sensor can see through walls but at a limited range. Bypasses line of sight but is constrained by range
* Glitch dash can teleport to any suspicious sound. Bypasses distance and time, but is constrained by detection
* Tracker always knows where you are. Bypasses detection, but is constrained by pathing and time

## Filters
Filters are a global change that **warps **the player's experience of the **same content**
So even if they played the same level twice, it would feel very different.

Examples of filters (from Heat Signature):
Mission clauses: (In HS these are optional for bonus pay)
* Don't kill anyone
* Kill anyone who sees you
* Don't harm anyone or be seen

Alarm types: (when you do trip the alarm)
* By default, they head to the station, putting a timer on the rest of the level. Time constraint
* Target flees (on capture missions). Another timer, but very pathing focused opening up options for traps and such
* No alarm, makes combat more viable

Player Character traits: (inherently changes how you approach a run)
* Pass out after teleport
* Nothing recharges, all items disposable
* Shaky hands can't use guns