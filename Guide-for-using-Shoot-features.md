```
    Shoot:
        Invisible_Projectiles: <Boolean>
        Disabled_Regions: <String>,<String>,<etc.>
        Custom_Prepare_Shoot_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Pre_Shoot_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Shoot_Sound: <String>-<Double>-<Double>,<etc.>
        Require_Both_Hands: <Boolean>
        Require_Both_Hands_Message: <String>
        Shoot_Run_Command: <String>,<String>,<etc.>
        Potions_Affect_Spread: <String>-<Double>-<Integer>,<String>-<Double>-<Integer>,<etc.>
        Potions_Affect_Fire_Rate: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Trails:
            Default_Trail: <String>
            Trail: <String>,<etc.>
        Projectile_Control:
            Velocity_Update_Interval: <Integer>
            Control_Access_After: <Integer>
            Lose_Control_Distance: <Integer>
            Lose_Control_Time: <Integer>
            Lost_Control_Message: <String>
        Homing_Projectiles:
            Radius_To_Nearest_Entity: <Integer>
            Projectile_Turn_Ratio: <Double>
            Crosshair_To_Lock: <Boolean>
            Message_To_Shooter: <String>
            Message_To_Victim: <String>
            Sound_To_Shooter: <String>-<Double>-<Double>,<etc.>
            Sound_To_Victim: <String>-<Double>-<Double>,<etc.>
            Lose_Control_Time: <Integer>
            Lost_Control_Message: <String>
            Entity_Target_Blacklist: <Boolean>
            Entity_Target_List:
            - <String>
            - <etc.>
        Bouncing_Projectiles:
            Decrese_Velocity_Per_Bounce: <Double>
            Minium_Velocity: <Double>
            Bounce_Amount: <Integer>
        Increasing_Fire_Rate:
            Starting_Rate: <Integer>
            Add_Rate_Per_Shot: <Integer>
            Minium_Rate_For_Shot: <Integer>
            Maxium_Rate_For_Shot: <Integer>
            Decrease_Back_to_Starting_Rate:
                Minium_Milliseconds: <Integer>
                Maxium_Milliseconds: <Integer>
        Custom_Bullet_Spread:
            Maxium_Y_Spread_Lower: <Double>
            Maxium_Y_Spread_Higher: <Double>
            Minium_Starting_Y_Spread: <Double>
            Maxium_Starting_Y_Spread: <Double>
            Decrease_Spread_Back_to_Normal:
                Minium_Milliseconds: <Integer>
                Maxium_Milliseconds: <Integer>
            While_Zooming:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Sneaking:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Standing_Or_Walking:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Sprinting:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
            While_Not_Touching_Ground:
                ZX_Spread: <Double>
                Increase_Y_Spread_Per_Shot: <Double>
        Bullet_Drop:
            Maxium_Distance_To_Targeted_Block: <Integer>
            Drop_Bullet_Above_Amount: <Integer>
        Delay_Bar:
            Left_Color: <String>
            Right_Color: <String>
            Symbol: <String>
            Symbol_Amount: <Integer>
            Action_Bar: <String>
            Title: <String>
            Subtitle: <String>
            End_Message: <String>
            End_Action_Bar: <String>
            End_Title: <String>
            End_Subtitle: <String>
        Camera_Recoil:
            Upwards:
                Minium: <Double>
                Maxium: <Double>
            Sideways:
                Minium: <Double>
                Maxium: <Double>
```

#### Invisible_Projectiles ####

若该项为 ```true``` 发射的子弹将会隐藏。
注: 只对 ```arrow```, ```snowball```, ```egg``` 有效。

#### Disabled_Regions ####

设置在哪些区域禁止武器射击。  
注: WorldGuard设置的区域。 

#### Custom_Prepare_Shoot_Sound ####

当玩家的武器准备好射击时在他的位置播放制定音效。  
格式: ```<音效名>,<音量>,<音高>```  

#### Custom_Pre_Shoot_Sound ####

在玩家位置播放制定音效  
格式: ```<Sound>,<Volume>,<Pitch>```  

#### Custom_Shoot_Sound ####

在玩家站立位置播放制定的射击音效。
格式: ```<Sound>,<Volume>,<Pitch>```  

#### Require_Both_Hands ####

若该项为 true 则当玩家副手有其他物品的时候无法持有武器。 
注: 如果使用 ```Copy_Weapon_To_Off_Hand``` 则玩家在副手持有允许的物品时可以装备武器。

#### Require_Both_Hands_Message ####

当选项 ```Require_Both_Hands``` 为 true 且玩家副手持有物品时装备武器会收到这条信息。

#### Shoot_Run_Command ####

使射击者或后台在射击者射击时运行指令。 
提示: #P# (射击者) 或 #C# (后台) 写在指令开头以确立执行命令者。 
提示:  
 * ```#PLAYER#``` 指代射击者的玩家名。
 * ```#WEAPON#``` 指代射击的武器。

#### Potions_Affect_Spread ####

设置药水效果对子弹分散程度（射击精准度）的影响。

[药水效果列表](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-potion-effect-types)  
格式: ```<药水效果种类>-<改变率>-<药水增益程度>,<etc.>```  
注意: 被药水影响后的子弹分散程度为 当前分散度 * 改变率。所以如果改变率为 ```0.6``` 则最后的分散度为原来的 ```60%``` ，如果改变率为 ```1.4``` 那么最后的分散程度为原来的 ```140%```.  
注: 药水增益程度不是必要的选项，同样你可以使用这个格式 ```<药水效果种类>-<改变率>,<etc.>```  
提示: 该项同样可影响custom spread。  

#### Potions_Affect_Fire_Rate ####

设置药水效果对射击频率的影响

[药水效果列表](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-potion-effect-types)  
格式: ```<药水效果种类>-<改变率>-<药水增益程度>,<etc.>```  
注意: 被药水影响后的射击频率为 当前射击频率 + 改变率。所以若改变率数值为 ```+ (正数)``` 则射击频率是 ```增大``` 的。反之若数值为 ```- (负数)``` 则射击频率会```减小```。  
注: 药水增益程度不是必要的选项，同样你可以使用这个格式 ```<药水效果种类>-<改变率>,<etc.>``` 。  

### Trails ###

 * Use_GUI_To_Select_Trails
   * 若该项为 ```true``` 且不作其他变更，默认弹道特效会变为 ```Default_Trail```。 
   * 注意: 开启该项之后玩家可以使用GUI界面改变弹道特效。

 * Default_Trail
   * 设置武器的基础弹道特效。
   * 注意: 弹道特效的名称需使用Trails文件里面设置的名称。

 * GUI_Name
   * 设置弹道特效GUI的名称。 
   * 注意: 切勿在同类型该项使用相同的名称。
   * **TIP;** 你可以作出不明显、不易察觉的变动。
   例如把```GUI_Name: "&c- &7Trail &c-"``` 改为 ```GUI_Name: "&c&c- &7Trail &c-"```

 * Trail
   * 设置武器的弹道特效（可以使用多个）。
   * 注意: 如果你想使用多个弹道特效可用 ```,``` 隔开。例如：```Trail: "Trail1,Trail2,Trail3"```  
   * 注意: 若 ```Use_GUI_To_Select_Trails``` 为 ```true``` 那么该项设置的所有弹道特效都会被加入GUI供玩家选择。

#### Trails文件配置 ####

# 弹射物 #

```
ProjectileTrail:
    Trail: <String>
    Trail_Color: <Integer>-<Integer>-<Integer>
    Trail_Settings:
        Speed: <Double>
        Particle_Count: <Integer>
    Trail_Catch:
        Required_Distance_To_Catch: <Double>
        Space_Between_Trails: <Double>
    Item:
        Item_Type: <String>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

这是一个弹射物为普通弹射物时使用弹道特效的例子。  

只有 ```Trail``` 为弹道特效的必要项，其余皆为可选附加项。 

注意: Item（显示物品）只会在启用弹道GUI时被使用。
 
注意: ```Trail_Catch```  是弹道特效中用以防止子弹速度较快的武器弹道粒子间的间隙过大的选项。 

举个例子，一个武器的 ```Projectile_Speed``` 为 ```100``` 你应该使用这些选项来“抓住”粒子特效，不让它们间距过大。```Required_Distance_To_Catch: 1.0```and```Space_Between_Trails: 1.0```

栗子:

```
PiercedSmoke:
    Trail: "LARGE_SMOKE"
    Trail_Settings:
        Speed: 0.15
        Particle_Count: 3
```

```Trail_Color``` 使用 RGB 颜色值。 在下例中 ```Rainbow``` 的颜色是随机的，正因为这随机的颜色才造就了彩虹特效. 
   例子 ```Trail_Color: "0-0-0"``` 的弹道特效应为黑色。
```
Rainbow:
    Trail: "COLOURED_DUST"
    Trail_Color: "300-500-400"
```

```
Flame:
    Trail: "FLAME"
```

# 激光 #

```
EnergyTrail:
    Trail: <String>
    Trail_Radius: <Integer>
    Trail_Go_Through: <String>
    Space_Between_Trails: <Double>
    Trail_Color: <Integer>-<Integer>-<Integer>
    Trail_Settings:
        Speed: <Double>
        Particle_Count: <Integer>
    Circle:
        Maxium_Circle_Size: <Double>
        Non_Increasing_Circle: <Boolean>
    Item:
        Item_Type: <String>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

这是一个弹射物为激光时使用弹道特效的例子。
 
仅 ```Trail``` 和 ```Trail_Radius``` 是激光弹道特效的必要项，其余皆为附加项。 

注意: Item（显示物品）只会在启用弹道GUI时被使用。
  
注意: ```Maxium_Circle_Size``` 可用以代替直线型弹道如果你想使用圈形弹道。 
举个例子，如果你想要你武器的激光在3.5的半径范围内照成伤害，就把该项设为 ```3.5```。

注意: ```Non_Increasing_Circle``` 值为 ```true``` 的话意味着圈的半径稳定为最大范围 ```Maxium_Circle_Size``` 
反之若为 ```false``` 则意味着圈会缓慢增长至最大范围 ```Maxium_Circle_Size``` 。

```Trail_Go_Through(激光可穿过的东西）``` 可以是 ```all```, ```none```, ```entities``` 或 ```walls```.  
 * ```all``` 意味着可以穿过任何实体和方块。  
 * ```none``` 意味着实体方块都无法穿过。 
 * ```entities``` 意味着可以穿过实体但无法穿过方块。 
 * ```walls``` 意味着可以穿过方块但无法穿过实体。  

例子:

```
PiercedMagic:
    Trail: "WITCH_MAGIC"
    Trail_Radius: 29
    Trail_Go_Through: "entities"
    Space_Between_Trails: 1.5
    Trail_Settings:
        Speed: 0.1
        Particle_Count: 3

```

```Trail_Color``` 使用 RGB 颜色值。在下例中 ```StraightRainbow``` 的颜色是随机的，如此一来就形成了彩虹的特效。
   例子 ```Trail_Color: "0-0-0"``` 的弹道特效为黑色。
```
StraightRainbow:
    Trail: "COLOURED_DUST"
    Trail_Radius: 30
    Trail_Go_Through: "entities"
    Space_Between_Trails: 0.5
    Trail_Color: "300-500-400"
```

```
Crit:
    Trail: "CRIT"
    Trail_Radius: 30
```

### Projectile_Control ###

```Projectile_Control``` 设置【弹射物控制】配件可在此借鉴。
```
Velocity_Update_Interval: 5
Control_Access_After: 30
Lose_Control_Distance: 100
Lose_Control_Time: 140
Lost_Control_Message: "&7You have lost control to projectile!"
```

 * Velocity_Update_Interval  
   * Determines when projectile's velocity should be updated to right direction.

 * Control_Access_After  
   * Determines the time after shot player gets control to projectile.

 * Lose_Control_Distance  
   * Determines how far projectile can travel before player loses control projectile.

 * Lose_Control_Time  
   * Determines time after players loses control to projectile.

 * Lost_Control_Message  
   * Message player gets when he loses control to projectile.

### Homing_Projectiles ###

Example taken from ```Homing_Projectiles``` attachment.
```
Homing_Projectiles:
    Attachments_Which_Denies: "Projectile_Control,Bouncing_Projectiles"
    Radius_To_Nearest_Entity: 48
    Projectile_Turn_Ratio: 0.16
    Crosshair_To_Lock: false
    Message_To_Shooter: "&7You launched homing projectile to seek &c#VICTIM#&7!"
    Message_To_Victim: "&7You are being chased by &c#SHOOTER# &7homing projectile!"
    Lose_Control_Time: 100
    Lost_Control_Message: "&7Homing Projectile lost control to its target!"
```

 * Radius_To_Nearest_Entity
   * If victim is further than this radius player's homing projectiles can't try to target victim.
 * Projectile_Turn_Ratio:
   * Choose how fast projectile turns to target
 * Crosshair_To_Lock
   * If ```true``` then only victims in player's crosshair can get locked to homing projectile's target.
 * Message_To_Shooter
   * Determines the message sent for shooter when homing projectiles finds target.
   * Note:
     * ```#SHOOTER#``` is replaced to shooter's name.
     * ```#VICTIM#``` is replaced to victim's name.
 * Message_To_Victim
   * Determines the message sent for victim when homing projectiles lock to him.
   * Note:
     * ```#SHOOTER#``` is replaced to shooter's name.
     * ```#VICTIM#``` is replaced to victim's name.
 * Sound_To_Shooter
   * Plays custom sound at player's location.  
   * Note: ```<Sound>,<Volume>,<Pitch>```  
 * Sound_To_Victim
   * Plays custom sound at victim's location.  
   * Note: ```<Sound>,<Volume>,<Pitch>```  
 * Lose_Control_Time
   * Determines after how many ticks homing projectile will stop chasing victim.
 * Lost_Control_Message
   * Determines the message sent for player when homing projectile stops chasing its target.
   * Note:
     * ```#SHOOTER#``` is replaced to shooter's name.
     * ```#VICTIM#``` is replaced to victim's name.
 * Entity_Target_Blacklist
   * If ```false``` then entities listed in ```Entity_Target_List``` can only be targeted.
 * Entity_Target_List
   * Choose which entities homing projectiles can target
   * Note: [Entity type list](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/The-complete-guide-to-CrackShotPlus#list-of-entity-types)

### Bouncing_Projectiles ###

Example taken from ```Bouncing_Projectiles``` attachment.
```
Decrese_Velocity_Per_Bounce: 0.6
Minium_Velocity: 0.6
Bounce_Amount: 3
```

 * Decrese_Velocity_Per_Bounce
   * Determines how much projectile's speed is decreased per bounce.
   * ```0.6``` is recommended. If this value is higher than ```1.0``` then projectile's speed will be increased.
 * Minium_Velocity
   * Determines minium speed for projectile on bounce to keep bouncing.
   * ```0.6``` is recommended for this also.
 * Bounce_Amount
   * Determines maxium amount of bounces for projectile.

### Increasing_Fire_Rate ###

Example taken from ```Gauss``` weapon.
```
Starting_Rate: 1
Add_Rate_Per_Shot: 1
Minium_Rate_For_Shot: 1
Maxium_Rate_For_Shot: 3
Decrease_Back_to_Starting_Rate:
    Minium_Milliseconds: 700
    Maxium_Milliseconds: 1000
```

 * Starting_Rate
   * Determines starting fire rate
   * Note: Value needs to be between ```1``` and ```16```.
 * Add_Rate_Per_Shot
   * Determines how much fire rate is added per shot.
   * Note: Use negative values to decrease fire rate per shot.
 * Minium_Rate_For_Shot
   * Determines minium fire rate for weapon.
   * Note: Value needs to be between ```1``` and ```16```.
 * Maxium_Rate_For_Shot
   * Determines maxium fire rate for weapon.
   * Note: Value needs to be between ```1``` and ```16```.
 * Decrease_Back_to_Starting_Rate
   * Minium_Milliseconds
     * Determines minium time in milliseconds after weapon's fire rate is decreased back to ```Starting_Rate```.
     * Note: ```1000``` = 1 second.
   * Maxium_Milliseconds
     * Determines maxium time in milliseconds after weapon's fire rate is decreased back to ```Starting_Rate```.
     * Note: ```1000``` = 1 second.

### Custom_Bullet_Spread ###

Example taken from ```AK-47``` weapon.
```
Maxium_Y_Spread_Lower: 0.4
Maxium_Y_Spread_Higher: 0.5
Minium_Starting_Y_Spread: 0.001
Maxium_Starting_Y_Spread: 0.003
Decrease_Spread_Back_to_Normal:
    Minium_Milliseconds: 1200
    Maxium_Milliseconds: 1800
While_Zooming:
    ZX_Spread: 0.02
    Increase_Y_Spread_Per_Shot: 0.004
While_Sneaking:
    ZX_Spread: 0.04
    Increase_Y_Spread_Per_Shot: 0.006
While_Standing_Or_Walking:
    ZX_Spread: 0.06
    Increase_Y_Spread_Per_Shot: 0.008
While_Sprinting:
    ZX_Spread: 0.08
    Increase_Y_Spread_Per_Shot: 0.01
While_Not_Touching_Ground:
    ZX_Spread: 0.1
    Increase_Y_Spread_Per_Shot: 0.012
```

 * Maxium_Y_Spread_Lower
   * Determines maxium amount of Y spread for lower value.
   * Note: This needs to be lower than ```Maxium_Y_Spread_Higher```.
 * Maxium_Y_Spread_Higher
   * Determines maxium amount of Y spread for higher value.
   * Note: This needs to be higher than ```Maxium_Y_Spread_Lower```.
 * Minium_Starting_Y_Spread
   * Determines minium amount for Y starting spread.
 * Maxium_Starting_Y_Spread
   * Determines maxium amount for Y starting spread.
 * Decrease_Spread_Back_to_Normal
   * Minium_Milliseconds
     * Determines minium time in milliseconds after weapon's spread is decreased back to ```Minium_Starting_Y_Spread``` and ```Maxium_Starting_Y_Spread```.
     * Note: ```1000``` = 1 second.
   * Maxium_Milliseconds
     * Determines maxium time in milliseconds after weapon's spread is decreased back to ```Minium_Starting_Y_Spread``` and ```Maxium_Starting_Y_Spread```.
     * Note: ```1000``` = 1 second.
 * ZX_Spread
   * Determines width spread per circumstance.
 * Increase_Y_Spread_Per_Shot
   * Determines height spread increase per circumstance.

### Bullet_Drop ###

 * Maxium_Distance_To_Targeted_Block
   * Determines maxium distance from where block can be taken for bullet to drop.
 * Drop_Bullet_Above_Amount
   * Determines how many blocks above bullet is droppen from chosen block.

### Delay_Bar ###

This works almost exactly like visual reload(take a look into it if you haven't yet), but time is taken from weapon's CrackShot node ```Delay_Between_Shots```.  
Note these in ```Action_Bar```, ```Title``` and ```Subtitle```:  
 * These messages are sent during delay is active.
 * ```#WEAPON#``` is replaced to weapon's name.
 * ```#BAR#``` is replaced to your chosen ```Symbol```, ```Symbol_Amount```, etc.
 * ```#TIME#``` is replaced to time left in delay.  

Note these in ```End_Message```, ```End_Action_Bar```, ```End_Title``` and ```End_Subtitle```:  
 * These messages are sent when delay has ended.
 * ```#WEAPON#``` is replaced to weapon's name.
 * ```#SLOT#``` is replaced to integer of slot where weapon's delay ended.

### Camera_Recoil ###

This node is recommended to use with very slow firing weapons such as Bolt-Action Sniper Rifles, Pump-Action Shotguns or Single Bullet per mag weapons due to players can't run so well while firing weapons with camera recoil.
 * Upwards
   * Determines how much after shot player's view is moved up (minium & maxium)
   * Negative value = down & positive value = up
 * Sideways
   * Determines how much after shot player's view is moved sideways (minium & maxium)
   * Negative value = left & positive value = right