2020/8/29

I tested and concluded the following results months ago and recently. The conclusions might be wrong since no systematic experiments were conducted. I'd appreciate it if you can point out any mistake I made.

You may also want to read [Buffs and Debuffs, and Interactions](https://nichegamescom.wordpress.com/2019/05/22/tactics-ogre-ov-debuffs-statuses-and-interactions-guide/) on Coffee Potato's blog. I learned a lot from his post, but also found that there are many mistakes, especially when it comes to some percentage calculation. In fact, many buffs and debuffs have been included in raics' damage calculation sheet, so I recommend reading it in the meantime.

## TP and MP

- TP generation speed is about 2 TP per 20 RT. They increase two by two, rather than one by one.
- MP generation speed is about 1.1x TP generation speed.
- TP gained by phisical attack = 0.25 * damage dealt + 0.4 * damage received
- Clarity 1 = 1.2x speed, Clarity 2 = 1.44x speed, Clarity 3 = 1.2^3x speed and so on. Tactician is also 1.2 and 1.44, respectively.
- Max TP doesn't boost TP generation speed, so does higher MP.

## Buffs, Debuffs, and Interactions

- When a unit is inflicted Slow, his RT is increased by 25% instantly. Then his total RT becomes 125% of the original until slow expires.
- When a unit is quicken, his RT is decreased by 25% instantly. Then his total RT becomes 75% of the original until quicken expires.
- Instill element bonus = 0.25 * total damage. It doesn't interact with ele aug.
  - According to raics, the instill skill also passively reduces the final damage received in that element by 4% per augment rank, in addition to augment reducing the element overhead. (2021/3/5)
- Curse suppresses Couterhit.
- Shackle doesn't suppress Counterhit.
- Leaden invalidates Waterwalk.
- Leaden prevents units from being knocked back since its icon seems quite heavy. Watch the video [here](https://www.acfun.cn/v/ac17664467_2) at around 29:20. (2020/8/30)
- Leaden reduces (physical) evasion by 30% (absolute value). (2020/8/30) raics: About leaden, it reduces melee evasion by 30% and ranged evasion by 40%
- Stun also reduces evasion, read more on [小ネタ・裏技 - タクティクスオウガ 運命の輪 攻略Wiki](http://masterwiki.net/tacticsogre/?%BE%AE%A5%CD%A5%BF%A1%A6%CE%A2%B5%BB#l4ad1fd8) (2020/9/14)
- As raics said, the poison damage is scheduled to be dealt every 50RT and is actually dealt when some unit is about to take his turn (the system will check if 50RT passes). (2021/2/8)

```
Version: 0.963

shackle (fire) lasts 3 turn
petrify (earth) 3 turn
sleep (light) 3 turn
stop (ice) 350 rt

find that if it is a turn based status, 
then the focus will be redirected temporaily to the target when his turn comes

slow (water) 350 (?) rt
quicken 350 (?) rt
shackle (dark) 2 turn
stop (dark) 250 (?) rt

Note: raics said slow lasts 450 RT.

when unit is incap, his rt cost is doubled
poisson (corrosion): 10 damage per around ? rt 9-10 (?) times in total
regenerate: about 10 times in total
```

## Misc

- When an enemy is bound and he uses an item to recover, then this turn he won't move.
- Enmies don't know if a unit has steadfast or not, so they always try to push back units (typically using a shield) standing near the pit. We can leverage this and deploy units with steadfast near the pit so that AI tends to use shields to hit them.
- Faces (provided by raics)

![Provided by raics](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/20200830162245957_10041.png)

- XX Ward / Absorb MP can be used to deal with Decoy. (2020/8/30)
- [Damage calculation manual](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/wiki/Stats-and-damage-calculation-manual) (2020/9/18)

- weather

| acc       | sunny | cloudy | light rain/snow | rain/snow | heavy rain/snow |
| ------ | ----- | ------ | --------------- | --------- | --------------- |
| melee  | 0%    | -10%   | -10%            | -20%      | -30%            |
| ranged | 0%    | -10%   | -20%            | -35%      | -50%            |

2020/9/30
- [小ネタ・裏技 - タクティクスオウガ 運命の輪 攻略Wiki](http://masterwiki.net/tacticsogre/?%BE%AE%A5ͥ%BF%A1%A6΢%B5%BB#l4ad1fd8)
- Stun reduces evasion by 20%, both melee and ranged.
- Bad weather also affects melee acc.
- Monsters' heights are 3 and can serve as stepping stones (ladder) for allies, so jump skill is essential to make use of this.
- Monsters can attack 3 height higher units, rather than 2 height higher as normal units.
- Rampart aura is active on tiles with elve difference <= 3.
- As bind/shackle/stop overwrite each other, an interesting trick is to use bind to remove shackle/stop on your allies, though I haven't found a chance to apply it.


![](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/Snipaste_2021-01-26_14-55-40.png)
![](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/Snipaste_2021-01-26_14-56-13.png)
![](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/0_059.jpg)
![](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/Snipaste_2021-01-26_14-56-46.png)
![](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/Snipaste_2021-01-26_14-57-23.png)
![](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/Snipaste_2021-01-26_14-57-51.png)
![](https://github.com/Shiina18/tactics_ogre_one_vision_mod_challenges/blob/master/assets/images/Snipaste_2021-01-26_14-58-12.png)