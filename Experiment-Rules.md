Easier to track.

Compared with common rules, some clauses are modified, and some are just removed. Note that the complicated Heal, Obstacle clauses are removed. Stop Ward and Rattle are not banned anymore, and instead they are nerfed by my custom codes.

Endgame options are not considered yet. Designed for around lv. 20, which is the most interesting level interval.

The major parameters are as follows. Try using fewer resources.

- Number of units on the party
- Number of units with special classes
- Level of units
- Rank of skills for players and enemies
- Number of units able to use heal moves

```
_C1 weather always indoor
_L 0x0053FCB4 0x00000000
```

2021/4/4

- **Apply the codes [here](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/wiki/Cheatcode-generator#balance-codes)**. The codes may be updated from time to time. Check the timestamp there for the newest code.
- **Banned**
    - All consumables except Shiftstone. Grenades are also banned (e.g. Flashband Manual). Also, it means Booby Trap is banned.
    - **Harvest Dance**, Circle of Life (Song).
    - Heal 2/3/4, Allheal 1/2/3. It means that only **Heal 1** is allowed and it is nerfed.
    - Octopus, and the undead.
    - Using Dragonslayer or Beastslayer.
    - Skills that can create obstacles, e.g. Phalanx, Barricade, Jack-o'-Lantern.
    - **You may not use anti-undead weapons to attack the undead, e.g. baldur ones**.
    - Drop only spells
        - Draconic: AOE damage, Soul Harvest, Renewal, Protection, Spellguard, Thaumaturgy (purchasable after CODA), Springboard, Teleport, Holy Shield, Martydom. So very few Draconics are allowed, and in fact AI only equips those spells.
        - Necros: Putrify 2, Frenzy, Tainted Love. **Black Plume is allowed.**
        - Decay 2
        - Prodigize (Spendthrift) and Breed Suspicion (Paranoia). They were enemy exclusive.

## When building teams

- **4 Skill Clause** - Every unit can only have up to 4 skills equipped.
    - It provides very great balance, while maintains features of classes.
- **Class Clause** 
    - If two units are of the same class, they must not have **any** duplicate skill. 
        - Skills like XX 1, XX 2 are counted as one skill, e.g. Clarity, Rampart. Instill elements are counted as one skill, XX Resonance are one skill.
    - A team cannot have more than 1 units with special (unique) classes in a 8-unit team, and 2 specials in a 10-unit team, 3 in 12-unit, 0 in 6-unit. Any wingedman, angel knight is counted as special no matter what class he is.
- **New Heal Clause** - You may not have more than N + 0.5 units on the party able to use heal moves, where N = # of clerics and necros on the enemy team. It is not hard restricted, but using fewer units able to heal is recommended.
    - Heal moves include anything that recovers HP, like **Aegis**.
    - Heal moves that only recover HP for the user himself are counted as half, e.g. HP Infusion, Devour, **Drain Heart** and moves like that which drain HP from others.
    - Lancet is not counted as heal moves.
    - This is a new clause that needs tests.
- **Gear Clause** 
    - Only lv. 1~27 non-legendary gears are allowed to use. Exceptions: lv. 30 cudgels and Lv. 28 bows, xbows are allowed.
    - For accessaries, only 10 kinds of rings are allowed: lv. 1 ones (warrior's ring, defender's ring) and lv. 8 ones (ring of str/vit/.../res/luck).
    - Different units may not have the same weapon.
        - For example, if one unit dual equips Ninjato (1H katana), then other units may not equip Ninjato but can equip other 1H katana.
    - Different units may not have the same non-weapon gears with a use effect. For example, only one unit may equip Cloud Shoes.

## When playing

- **Objection Clause** - The objection is always to "vanquish them all".
    - It usually means you have to kill all other enemies, including reinforcements, before killing the boss, making the game much longer and harder.
- **Incap Clause** - Units shouldn't lose life (hearts): units must be teleported out before he is incapacitated and three countdowns run out.
- **Shutdown Clause** - Player loses immediately if putting a new enemy in shutdown status while there are other enemies already in shutdown status. **See the alternative rules to remove this clause.**
    - Shutdown status is defined as Sleep, Petrify, Shackle and Stop, **Charm and Bewitched**.
    - It is ok to shutdown multiple units in one action (AOE).
    - Note that if you have one enemy shutdown, the charmed one might make another shutdown so you lose immediately according to the rule. Be careful.
- **Fair-play Clause**
    - Do not abuse Chariot.
    - No Tarot card stat bonus and anything (e.g. food) that could boost stat. And body swapping is not allowed.
    - No grinding to achieve higher levels and skill ranks than enemies.
    - If a class can learn a skill by himself, then he can't equip the skill if the learning level is higher than class' current level. For example, you can't transfer Clarity 2 to Spellblade at level 18 since Spellblade can learn it at level 21.

## Alternative rules

To remove Shutdown Clause the following rules might be used instead.

- **Newly Banned**
  - Major debuffs are banned: Stormbound, Petrifog, Rattle, Sludgebind, Brimstone, Timestop, Oblivion, Charm, Shackle, Petriburst, Stasis, Tainted Love.
  - You may not use finishers to inflict guaranteed shutdowns, e.g. rank 4 finisher of bows, rank 2 finisher of 1h katanas. Note that it is ok to kill units with those finishers since there will be no status inflicted.
  - Skills guaranteed to inflict shutdowns on its own: e.g. Bloody Mary, Fell Seal.
  - Sleep/Charm fans, and shutdown blowguns.

To remove some restrictions on the number of units.

```
M = # of units on the party
+ 0.5 * # of units with special classes
+ # of units able to heals on others
+ 0.5 * # of units only able to heal themselves
```

M <= maximum number of units allowed in this battle. Try using a team with a smaller M.

For example, if 12 is allowed, then you may have a team with 10 units where 2 units are able to use heals on others.

Note that, for example, a Sybil with Heal is counted as 2.5 units since it is a special class and is able to use heals on others; counted as 1.5 units if heal is not learnt.

## Deprecated

- **Interval Heal Clause** - A unit X may only use heals or use consumables when (1) there is an enemy Y doing those moves before X or there is a boss unit doing any main move before X; **AND** (2) there is no ally doing those moves between X and the Y.
    - Heals include any move that recovers HP (e.g. Aegis) and that can revive the undead. **Exception**: Lancet is not included. Drain Heart and moves like that which drain HP from others are not included.
    - Consumables required in Art of War are not counted and free to use, except bombs. Also, **Shiftstone** is free to use. **Using these things are not counted as "using consumables", so you can't use heals/consuambles if enemies use these.**
	- Main moves include attack, spell, special skill, use effects from gears, consumable. Moves include main moves and skills.
	- Say A1, A2, A3 are allies, B1, B2 are enemies. Turn order A1, B1 (use heals/consumables), A2 (can use heals/consumables), A3 (cannot if A2 did; can if A2 didn't).
	- It means you always use fewer heals or consumables than AI. And if you shut down clerics, you might also not have the chance to use heal moves because of that.