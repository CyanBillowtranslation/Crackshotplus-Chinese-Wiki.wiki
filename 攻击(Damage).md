```
    Damage:
        Damage_Hologram_Format: <String>
        Shooter_Knockback: <Double>
        Life_Steal: <Double>
        Potions_Affect_Headshot: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Potions_Affect_Backstab: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Potions_Affect_Critical_Hit: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Potions_Affect_Hit: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        No_Knockback:
            Affect_Players: <Boolean>
            Affect_Mobs_And_Animals: <Boolean>
        Title_And_Subtitle:
            Shooter:
                Headshot:
                    Title: <String>
                    Subtitle: <String>
                Backstab:
                    Title: <String>
                    Subtitle: <String>
                Critical_Hit:
                    Title: <String>
                    Subtitle: <String>
                Hit:
                    Title: <String>
                    Subtitle: <String>
            Victim:
                Headshot:
                    Title: <String>
                    Subtitle: <String>
                Backstab:
                    Title: <String>
                    Subtitle: <String>
                Critical_Hit:
                    Title: <String>
                    Subtitle: <String>
                Hit:
                    Title: <String>
                    Subtitle: <String>
        Spawn_Firework:
            Shape: <String>
            Color: <Integer>-<Integer>-<Integer>
            Flicker: <Boolean>
        Custom_Sounds:
            Shooter_Location:
                Headshot: <String>-<Double>-<Double>,<etc.>
                Backstab: <String>-<Double>-<Double>,<etc.>
                Critical_Hit: <String>-<Double>-<Double>,<etc.>
                Hit: <String>-<Double>-<Double>,<etc.>
            Victim_Location:
                Headshot: <String>-<Double>-<Double>,<etc.>
                Backstab: <String>-<Double>-<Double>,<etc.>
                Critical_Hit: <String>-<Double>-<Double>,<etc.>
                Hit: <String>-<Double>-<Double>,<etc.>
        Damage_Increase_Based_On_Armor:
            Helmet:
                LEATHER_HELMET: <Double>
                IRON_HELMET: <Double>
                CHAINMAIL_HELMET: <Double>
                GOLD_HELMET: <Double>
                DIAMOND_HELMET: <Double>
            Chestplate:
                LEATHER_CHESTPLATE: <Double>
                IRON_CHESTPLATE: <Double>
                CHAINMAIL_CHESTPLATE: <Double>
                GOLD_CHESTPLATE: <Double>
                DIAMOND_CHESTPLATE: <Double>
            Leggings:
                LEATHER_LEGGINGS: <Double>
                IRON_LEGGINGS: <Double>
                CHAINMAIL_LEGGINGS: <Double>
                GOLD_LEGGINGS: <Double>
                DIAMOND_LEGGINGS: <Double>
            Boots:
                LEATHER_BOOTS: <Double>
                IRON_BOOTS: <Double>
                CHAINMAIL_BOOTS: <Double>
                GOLD_BOOTS: <Double>
                DIAMOND_BOOTS: <Double>
        Run_Command:
            Headshot:
                Command: <String>,<String>,<etc.>
                Only_Player_Damage: <Boolean>
            Backstab:
                Command: <String>,<String>,<etc.>
                Only_Player_Damage: <Boolean>
            Critical_Hit:
                Command: <String>,<String>,<etc.>
                Only_Player_Damage: <Boolean>
            Hit:
                Command: <String>,<String>,<etc.>
                Only_Player_Damage: <Boolean>
```

### Damage_Hologram_Format ###

选择伤害全息图的信息。
提示: ```#DAMAGE#``` 指代伤害值。

### Shooter_Knockback ###

攻击时使攻击者后退(后坐力)。 
注: 负值使攻击者造成伤害时前进，反之，正值使攻击者后退。

### Life_Steal ###

设置造成伤害后恢复生命值的百分比。  
注意: 若生命偷取为负的百分数，则造成伤害时，玩家的生命值不增反减。 
Tip: ```-0.2``` 为 ```-20%``` 的生命偷取, ```0.6``` 为 ```60%``` 的生命偷取, ```1.0``` 为 ```100%``` 的生命偷取, ```1.5``` 为 ```150%``` 的生命偷取。生命偷取的基础算法为 ```最终造成的伤害值 * 生命偷取百分比```。

### Potions_Affect ###

设置药水效果对伤害的影响。

[点我查看所有药水效果](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/CrackShotPlus#list-of-potion-effect-types)  
格式: ```<药水效果种类>-<改变值>-<药水增益程度>,<etc.>```  
注: 最终伤害 = 当前伤害 + 改变值。所以若数值为 ```+ (正整数)``` 则伤害会增大，反之为 ```- (负整数)``` 伤害会减小。 
提示: 药水增益效果不是必要项，你可以直接采用这个格式```<药水效果种类>-<改变值>,<etc.>``` 。

### No_Knockback ###

 * Affect_Players
   * 若某武器该项为 ```true``` 则玩家不会被这把武器击退。
 * Affect_Mobs_And_Animals
   * 若某武器该项为 ```true``` 则动物和怪物不会被这把武器击退。
   * 注: 该项对动物和怪物们来说效果并不完美，但对玩家们完全奏效。

### Title_And_Subtitle ###

 * Shooter-射击者
   * 显示的标题和副标题信息取决于武器的状态。
   * 提示:
     * ```#DAMAGE#``` 指代武器的伤害值。
     * ```#SHOOTER#``` 指代射击者的名字。
     * ```#VICTIM#``` 指代受害者的名字。
 * Victim-被害者
   * 显示的标题和副标题信息取决于武器的状态。
   * 提示:
     * ```#DAMAGE#``` 指代武器的伤害值。
     * ```#SHOOTER#``` 指代射击者的名字。
     * ```#VICTIM#``` 指代受害者的名字。

### Spawn_Firework ###

生成烟花

下例取材于武器 ```Bazooka```
```
Shape: "BALL"
Color: "5-5-5"
Flicker: false
```

 * Shape
   * 设置烟花的形状
   * 提示: 可用的形状有 ```BALL(小球状)```, ```BALL_LARGE(大球状)```, ```BURST(爆裂形)```, ```CREEPER(爬行者)``` and ```STAR(星形)```

 * Color
   * 设置烟花的颜色，使用RGB颜色值。
   * 注: ```R-G-B``` 每个数值都要在```0```到```255```之间。
   * [点击这里查找想要的颜色](http://www.colorschemer.com/online.html)

 * Flicker
   * 若该项为```true``` 则烟花会闪烁。

### Custom_Sounds ###

 * Shooter_Location
   * 设置武器不同状态下攻击时在射击者的位置播放制定音效。
   * 格式: ```<音效名>,<音量>,<音高>```
 * Victim_Location
   * 设置武器不同状态下攻击时在被攻击者的位置播放制定音效。
   * 格式: ```<Sound>,<Volume>,<Pitch>```  

### Damage_Increase_Based_On_Armor ###

下例取材于武器 ```Gauss```
```
Helmet:
    LEATHER_HELMET: 1
    IRON_HELMET: 2
    CHAINMAIL_HELMET: 3
    GOLD_HELMET: 4
    DIAMOND_HELMET: 5
Chestplate:
    LEATHER_CHESTPLATE: 1
    IRON_CHESTPLATE: 2
    CHAINMAIL_CHESTPLATE: 4
    GOLD_CHESTPLATE: 5
    DIAMOND_CHESTPLATE: 7
Leggings:
    LEATHER_LEGGINGS: 1
    IRON_LEGGINGS: 2
    CHAINMAIL_LEGGINGS: 3
    GOLD_LEGGINGS: 4
    DIAMOND_LEGGINGS: 5
Boots:
    LEATHER_BOOTS: 1
    IRON_BOOTS: 2
    CHAINMAIL_BOOTS: 3
    GOLD_BOOTS: 4
    DIAMOND_BOOTS: 5
```

 * Helmet
   * 设置被攻击者头戴某物时增受的伤害值。
 * Chestplate
   * 设置被攻击者胸部佩戴某物时增受的伤害值。
 * Leggings
   * 设置被攻击者腿戴某物时增受的伤害值。
 * Boots
   * 设置被攻击者足戴某物时增受的伤害值。 

### Run_Command ###

#### Command ####  

 * Only_Player_Damage  
   * 若该项为 ```true``` 则 ```Command``` 只会在被害者是玩家的情况下运行。 

#### Command ####  

设置攻击者用处于特定状态的武器攻击被害者时运行指令。 
提示: 使用 #V# (被害者), #P# (攻击者) or #C# (后台) 开头以确立执行者。
提示:  
 * ```#DAMAGED#``` 指代被害者的名字。
 * ```#PLAYER#``` 指代攻击者的名字。
 * ```#WEAPON#``` 指代攻击者的武器名。 