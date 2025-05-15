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

```python
skill_names = {'b3': 'full ward', 'c3': 'invincible', 'c8': 'eagle eye 2'}
def set_skills(left, right, skill='c3', no=10):
    print(f'_C1 No.{left}-{right-1} units on field skill {no}={skill_names[skill]}')
    for i in range(left-1, right-1):
            loc = hex(0x105401D6 + 0x520*i + 0x6*(no-1))
            #loc = loc[:2] + '00' + loc[2:]
            print(f'_L {loc} 0x000000{skill}')

pos = 1
num = 1
set_skills(pos, pos+num)
set_skills(pos, pos+num, skill='b3', no=9)

def skills_10(left, right):
    print(f'_C1 No.{left}-{right-1} units on field have 10 skills')
    for i in range(left-1, right-1):
            loc = hex(0x005401D4 + 0x520*i)
            print(f'_L {loc} 0x0000000A')

skills_10(pos, pos+num)

# 54 rampart 5
# 115 evil deeds: hobble, frighten, slow in area
# 19e super long ranged aoe
# b3 full ward
# be invisibility: cannot be targeted. only prevents AI targeting the unit
# c3 invincible
# c8 eagle eye 2
```

What does invincible do? Don't trust people who don't even know the mechanism of damage calculation.

- For physical attack, it's an auto sneak attack with a different multiplier (1.2 instead of 1.3)
- For physical def, it's similar. 1.2x toughness and defense.
- I guess it's similar for magic attack.

```python
def learn_all_spells():
    print('_C1 learn all spells for everyone')
    for i in range(50):
        for j in range(10):
            print(f'_L {hex(0x202D8586 + i*0x48c + j*3)} 0x00FFFFFF')
```

```python
def ai(left, right):
    print(f'_C1 control No.{left}-{right-1} units on field')
    for i in range(left-1, right-1):
        loc = hex(0x00540183 + 0x520*i)[2:]
        loc = '0'*(8-len(loc)) + loc
        print(f'_L {loc} 0x00000000')
ai(1, 1+28)
```

```
credit: cryosaur
_C1 Warren Report advanced features
//unlock World Tarot and Chaos Frame
//allow the game to unlock others
_L 0x702FD60A 0x00000018
```

## Balance codes

Used for rules [here](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/wiki/Experiment-Rules).

- Heal 1 60MP 4RANGE. Note that the player can only use Heal 1, so enemies have cheap and strong heals exclusively.
- Kirin Blowgun 99RT 1RANGE.
- Remove the consumable requirement for aows.
- Shadowbind costs 30TP (to prevent AI spamming), Escalade and Waterstep cost 20TP (since only the player uses them).
- Stop Ward costs 80TP, Distill Life costs 50TP.
- Electrify 50MP. Purify 80MP.
- Stormbound and Sludgebind 4RANGE, Rattle 2RANGE 99RT.
- Fated Circle, Bullseye 40TP.

Buff: 

- Heal 2 costs 10MP for AI to use.
- Aegis 30TP since it is counted as a full heal move now.
- Berserk and Sneak Attack cost 20TP.
- Boulders have 28RT
- Summon Darkness costs 10MP
- Prodigize (Spendthrift) and Breed Suspicion (Paranoia) 30RT 10MP. The priority is very low for AI to use them. They will cast other spells if possible.

It will be tweaked from time to time.

```
_C1 modify things 0425
_L 0x104834b8 0x0000003c
_L 0x004834be 0x00000005
_L 0x10483518 0x0000000a
_L 0x104813b8 0x00000028
_L 0x10481a78 0x00000050
_L 0x10486398 0x00000032
_L 0x1048e378 0x0000001e
_L 0x004806fe 0x00000005
_L 0x00481473 0x00000063
_L 0x0048147e 0x00000003
_L 0x00481b3e 0x00000005
_L 0x1048d5f8 0x00000028
_L 0x104866f8 0x00000028
_L 0x1048e078 0x00000014
_L 0x1048bf78 0x00000014
_L 0x104870b8 0x00000050
_L 0x10485a98 0x0000001e
_L 0x10485b58 0x00000014
_L 0x10485bb8 0x00000014
_L 0x104824f8 0x00000028
_L 0x10482bb8 0x00000028
_L 0x10483ab8 0x00000028
_L 0x104854f8 0x0000000a
_L 0x00485253 0x0000001e
_L 0x10485258 0x0000000a
_L 0x004852b3 0x0000001e
_L 0x104852b8 0x0000000a
_L 0x00463146 0x0000001c
_L 0x004631be 0x0000001c
_L 0x00460a5e 0x00000063
_L 0x00460a53 0x00000005
_L 0x00460a54 0x00000001
_C1 no consumables required
_L 0x104824fa 0x00000000
_L 0x004824fc 0x00000000
_L 0x10482bba 0x00000000
_L 0x00482bbc 0x00000000
_L 0x10483aba 0x00000000
_L 0x00483abc 0x00000000
_L 0x10485a9a 0x00000000
_L 0x00485a9c 0x00000000
_L 0x10485b5a 0x00000000
_L 0x00485b5c 0x00000000
_L 0x10485bba 0x00000000
_L 0x00485bbc 0x00000000
_L 0x10485c1a 0x00000000
_L 0x00485c1c 0x00000000
_L 0x10485c7a 0x00000000
_L 0x00485c7c 0x00000000
_L 0x10485cda 0x00000000
_L 0x00485cdc 0x00000000
```

Generated by (the updating for python codes may be delayed)

```python
'''
17 35 53... 107 stormbound...timestop
128 oblivion

69 purify
139-145 heal..allheal3

202 Renweal
203 Protection
250 harvest dance

51 electrify

97 flashbang
115 tear gas
155 mustard bomb
240 shadowbind
242 monkey
243 stride
244 body swap
245 garrotte
246 paralysis

225 summon darkness
217 Tainted Love
218 Prodigize (Spendthrift)
219 Breed Suspicion (Paranoia)
220 Torment (Pain Aura)
221 Life Force
'''


'''
48BC13
69 fated circle
item 9 bullseye based on 486393
67 HP infusion
105 aegis
item 0 distill life based on 486393
113 time of need
168 selfless kiss
133 virtuous dance
item 82 feral remedy based on 486393

89 fearful impact
102 beastslayer
91 dragonslayer
46 fell seal
item 35 stopward based on 486393
77 torinoko
106 booby trap
169 vampiric kiss

100 barricade
71 palladium
117 phalanx
jack-o-lanten? forgot to test it

97 berserk
9 sneak attack

finisher + 390
43 from 4892D3 discord 
shadowbind
'''

'''
0x78*i + 0x00457A76
390 lob boulder
391 boulder toss
307 kirin blowgun
'''

def modify_helper(num, loc, value):
    loc = hex(0x60*num + loc)[2:]
    loc = '0'*(8-len(loc)) + loc
    value = hex(value%100)[2:]
    value = '0'*(8-len(value)) + value
    print(f'_L 0x{loc} 0x{value}')

def m(num, rt=None, cost=None, ran=None):
    # item + 264
    # skill + 500
    if rt is not None:
        modify_helper(num, 0x00480093, rt)
    if cost is not None:
        modify_helper(num, 0x10480098, cost)
    if ran is not None:
        # note that 5 means 4 range in real
        modify_helper(num, 0x0048009E, ran)
        
        

def modify():
    print('_C1 modify things')
    # location, RT, MP/TP cost
    # heal
    #m(139, 99, 20, 5)
    #m(140, 99, 50, 5)
    #m(141, 99, 80, 5)
    #m(142, 99, 99, 3)
    m(139, 99, 40, 6)
    #m(140, cost=30)
    # major heal
    #m(143, 99, 60, 4)
    #m(144, 99, 99, 3)
    #m(145, 99, 99, 2)
    #m(143, cost=30)
    # renewal
    m(202, cost=60, ran=5)
    # hp fusion is not nerfed since it only heals the user
    # and AI will use it
    # time of need
    # selfless kiss, virtuous dance, feral remedy
    # discord
    heals = [113+500,
             168+500, 133+500, 82+264,
             43+390]
    for i in heals:
        m(i, 99)
    # electrify
    m(51, cost=50)
    # purify
    m(69, 99, 60)
    # distill life
    # rt shouldn't be modifed since it is linked to mend leaf
    m(0+264, cost=50)
    # aegis
    #m(105+500, cost=60)

    # stormbound
    #m(17, ran=5)
    # rattle
    #m(17+18*2, 99, ran=3)
    # sludgebind
    #m(17+18*3, ran=5)

    # barricade
    #m(100+500, cost=60)
    # phalanx
    #m(117+500, cost=60)

    # fated circle
    m(69+500, cost=50)
    # bullseye
    m(9+264, cost=50)

    # berserk
    m(97+500, cost=20)
    # sneak attack
    m(9+500, cost=20)
    

    # stopward
    m(35+264, cost=80)

    # shadowbind
    m(240, cost=30)
    # monkey, stride
    m(242, cost=20)
    m(243, cost=20)
    # grenade
    for i in [97, 115, 155]:
        m(i, cost=40)

    # summon darkness
    m(225, cost=10)

    # 217 Tainted Love
    # 218 Prodigize (Spendthrift)
    # 219 Breed Suspicion (Paranoia)
    # 220 Torment (Pain Aura)
    #m(217, 50, 30)
    m(218, 30, 10)
    m(219, 30, 10)
    #m(220, 30, 20, 6)

    # boulders
    for i in [390, 391]:    
        loc = hex(0x78*i + 0x00457A76)[2:]
        loc = '0'*(8-len(loc)) + loc
        value = hex(28)[2:]
        value = '0'*(8-len(value)) + value
        print(f'_L 0x{loc} 0x{value}')

    # kirin blowgun
    i = 307
    loc = hex(0x78*i + 0x00457A76)[2:]
    loc = '0'*(8-len(loc)) + loc
    value = hex(99)[2:]
    value = '0'*(8-len(value)) + value
    print(f'_L 0x{loc} 0x{value}')

    loc = hex(0x78*i + 0x00457A6B)[2:]
    loc = '0'*(8-len(loc)) + loc
    value = hex(5)[2:]  # max range, different encoding
    value = '0'*(8-len(value)) + value
    print(f'_L 0x{loc} 0x{value}')

    
    loc = hex(0x78*i + 0x00457A6C)[2:]
    loc = '0'*(8-len(loc)) + loc
    value = hex(1)[2:]  # min range, different encoding
    value = '0'*(8-len(value)) + value
    print(f'_L 0x{loc} 0x{value}')


    loc = hex(0x78*i + 0x00457A84)[2:]
    loc = '0'*(8-len(loc)) + loc
    value = hex(30)[2:]  # weight
    value = '0'*(8-len(value)) + value
    print(f'_L 0x{loc} 0x{value}')


    
modify()

def con():
    print('_C1 no consumables required')
    for i in [97, 115, 155, 240] + list(range(242, 247)):
        loc = hex(0x60*i + 0x1048009A)[2:]
        #loc = hex(0x60*i + 0x00486393)[2:]
        loc = '0'*(8-len(loc)) + loc
        value = hex(0%100)[2:]
        #value= hex(99)[2:]
        value = '0'*(8-len(value)) + value
        print(f'_L 0x{loc} 0x{value}')
        
        loc = hex(0x60*i + 0x0048009C)[2:]
        #loc = hex(0x60*i + 0x00486393)[2:]
        loc = '0'*(8-len(loc)) + loc
        value = hex(0%100)[2:]
        #value= hex(99)[2:]
        value = '0'*(8-len(value)) + value
        print(f'_L 0x{loc} 0x{value}')

        

#con()
```

```
there's a code that unlocks all enemies on every map
Zeke — 6:39 AM
its a cheat, and its very silly on some maps
Zeke — 6:39 AM

_C0 Always Spawn Enemies
_L 0x20027408 0x00000000
_L 0x2002740C 0x00000000
_C0 Spawn Maximum Enemies
_L 0x200271CC 0x201E0032
```