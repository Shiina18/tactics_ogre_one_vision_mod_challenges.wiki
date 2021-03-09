I wrote several simple Python scripts to modify stats and strengthen enemies. 

[Tutorial](https://www.youtube.com/watch?v=JczBuTaADOI&list=PLe9SLfIN-tRglEfG7RnN7vex68fE2asdD)

```python
def skill_rank(left, right, rank=8):
    '''
    example: skill_rank(11, 11+12, 6)
    
    then all the skill ranks of the 11th - 22nd units (12 in total)
    on the field will be set rank 6,
    and effect will remain after the battle for your own characters
 
    you may use it, say, when you have a party of 10 units,
    and there are 12 enemies. then all the enemy
    skill ranks will be set 6

    note that guest has a different order. e.g. when you have
    a party of 10 units and a guest, the guest may not be
    the 11th unit
    '''
    print(f'_C0 No.{left}-{right-1} units on field all skills rank {rank}')
    for i in range(left-1, right-1):
        for j in range(10):
            loc = hex(0x005401D8 + 0x520*i + 0x6*j)
            loc = loc[:2] + '00' + loc[2:]
            print(f'_L {loc} 0x0000000{rank}')

skill_rank(11, 11+12, 6)
```

```python
def cur_hp(left, right, hp=1):
    '''
    example: cur_hp(11, 11+12, 1)
    
    then all the current of the 11th - 22nd units (12 in total)
    will be set 1, and will be killed by one hit

    you may use it, say, when you have a party of 10 units,
    and there are 12 enemies. then you can sweeping them out easily.
    used to skip some boring and repetitive maps

    note that if boss is set 1 hp, then he won't be killed forever
    while if others are set 0 hp, then they won't die forever even
    though they have 0 hp
    '''
    print(f'_C0 No.{left}-{right-1} units on field HP {hp}')
    for i in range(left-1, right-1):
        loc = hex(0x10540140 + 0x520*i)
        print(f'_L {loc} 0x0000000{hp}')

cur_hp(11, 11+12, 1)
```

You can use `cur_hp` together with the following code to skip battles.

```
_C0 Action Infinite
_L 0x00E3132C 0x00000000
_L 0x00E3134C 0x00000000
_L 0x00E3136C 0x00000000
```

```python
def max_hp(units, hp=999):
    '''
    example: max_hp([1, 13, 15], hp=777)

    Then the 1st, 13th and 15th units on the battle field have 777HP.
    Can be used to buff enemies to make game harder.

    This one is trickier to use.
    You must turn on it first, then quick save,
    turn it off, finally load quick save.
    Better follow the tutorial.
    '''
    print(f'_C0 No.{units} units on field HP {hp}')
    hp = hex(hp)[2:]
    hp = '0'*(3-len(hp)) + hp
    for u in units:
        print(f'_L {hex(0x10540140+0x520*(u-1))} 0x00000{hp}')
        print(f'_L {hex(0x10540146+0x520*(u-1))} 0x00000{hp}')

max_hp([14, 15, 16, 17, 18], 999)
```

Other useful codes.

- [unlearn spell](https://www.tapatalk.com/groups/tactics_ogre_forums/unlearn-spell-codes-t936.html)

```
_C1 Unlearn All Spells Character Slot 1
_L 0x802d8586 0x00210001
_L 0x00000000 0x00000000

_C1 Unlearn All Spells Character Slot 2
_L 0x802d8a12 0x00210001
_L 0x00000000 0x00000000

apparently you get from 1 character to another by adding 48c to 0x802d8586.
```

```python
def unlearn_spells(units):
    print(f'_C1 Unlearn All Spells Character Slot {units}')
    for u in units:
        loc = hex(0x802d8586 + 0x48c*(u-1))
        print(f'_L {loc} 0x00210001')
        print('_L 0x00000000 0x00000000')
        
unlearn_spells(list(range(1, 51)))
```

```
_C1 Change any char into any job
_L 0x200E79BC 0x10000003
_L 0x200E79E0 0x10000003
_L 0x200FFDAC 0x00000000
_L 0x200FFDF4 0x57E00005
```

- [in-battle modification](https://www.tapatalk.com/groups/tactics_ogre_forums/cwcheats-database-t964-s120.html#p31653)
- [weather and prevailing elemental](https://www.tapatalk.com/groups/tactics_ogre_forums/cwcheats-database-t964-s190.html#p31752)
- [other codes](https://nichegamescom.wordpress.com/2019/04/08/tactics-ogre-cheat-codes/)

```
The most notable skills are:
0x002D85BA 0x00000010 = RAMPART AURA V
0x002D85C7 0x00000040 = INVISIBILITY (Cannot be targetted, still vulnerable to AOE)
0x002D85C8 0x00000008 = INVINCIBLE (Strengthen,Fortify,Spellcraft,and Resistance all-in-one. Same as individual versions of the higher tiers )
0x002D85C9 0x00000001 = EAGLE EYE II (Passive version of the Eagle Eye Action)
```