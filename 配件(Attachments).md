## *使用配件* ##

每个配件都有它对应的载体--物品，而那个物品正是安装到主武器所需要的。我个人更偏向于添加合成配方来合成配件。对于一些不需要做成可合成的配件就可以拿着武器输入```/attachment all```查看该武器的所有配件并把它们放入背包，然后制作管理员商店来出售他们。（方法不唯一，这里取的作者的意见。）

当你制定好你自己的获取配件方式之后就可以继续了。

所以，现在你的背包里面有了配件，接下来你要做的就是拿好你的武器，输入/attachment，就会出现一个3x9的GUI界面。将需要安装的配件放到第五格的空位，点击GUI中第三格（图标为石剑）的按钮即可安装，点击第七格（同为石剑）的按钮可卸下武器已安装的配件。 

```
    Attachment:
        Disable_Using_CS_Attachment_Without_CSP_Attachment: <Boolean>
        Unable_To_Change_To_CS_Attachment_Message: <String>
        Add_Attachment_GUI_Name: <String>
        Detach_Attachment_GUI_Name: <String>
        Attachments: <String>,<etc.>
        Maxium_Amount_Of_Attachments: <Integer>
```

### Disable_Using_CS_Attachment_Without_CSP_Attachment ###

若该项为 ```true``` 那么就只能给武器安装带有 ```Attachment_Toggle``` 选项为 ```true``` 的配件  

下面是带有此选项的附件例子。  
```
Attachment:
    Disable_Using_CS_Attachment_Without_CSP_Attachment: true
    Unable_To_Change_To_CS_Attachment_Message: "&7你需要添加榴弹发射器!&c!"
    Add_Attachment_GUI_Name: "&c- &7附件添加 &c-"
    Detach_Attachment_GUI_Name: "&c- &7配件拆除 &c-"
    Attachments: "榴弹发射器"
```

此后玩家需要给武器安装带有 ```Attachment_Toggle``` 选项为 true 的配件来切换射击模式

### Unable_To_Change_To_CS_Attachment_Message ###

当玩家试图切换武器的射击模式并且武器中没有任何已安装的配件的 ```Attachment_Toggle``` 选项为 ```true``` 时,玩家会收到这条信息。
```Disable_Using_CS_Attachment_Without_CSP_Attachment``` 确保该项开启才能使用此项。  

### Add_Attachment_GUI_Name ###

设置安装配件GUI的名称。 
注意: 不要在同类该选项中使用一样的GUI名称。  
**TIP;** 你可以作出细微的、不易察觉的变动,例如把 ```Add_Attachment_GUI_Name: "&c- &7配件安装 &c-"``` 改为 ```Add_Attachment_GUI_Name: "&c&c- &7配件安装 &c-"```

### Detach_Attachment_GUI_Name ###

设置拆除配件GUI的名称.  
注意: 不要在同类该选项中使用一样的GUI名称。 
**TIP;** 你可以作出细微的、不易察觉的变动,例如把 ```Detach_Attachment_GUI_Name: "&c- &7拆除配件 &c-"``` 改为 ```Detach_Attachment_GUI_Name: "&c&c- &7拆除配件 &c-"```

### Attachments ###

设置哪些配件可以安装到武器.  
注意: 如果你想让一个武器拥有多个可安装配件请使用```,``` 隔开. 例子 ```Attachments: "Attachment1,Attachment2,Attachment3"```  
注意: 配件名在Attachments文件夹中获取.  

### Maxium_Amount_Of_Attachments ###

设置这把武器能安装配件的最大限额.

#### Attachments 文件 ####

可合成配件总是不错的。  
合成配方的工作原理和CS插件一样 
[CrackShot](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#crafting):  
 * Amount = Quantity  
 * Shaped_Recipe = Shaped  
 * Recipe = Ingredients  

提示: 选项 ```Attachments_Which_Denies``` 可禁止玩家向武器里安装在其列表里的配件。

提示: ```Maxium_Stack_Amount``` 如果要堆叠完全相同的附件，则使用该项。默认可堆叠值为 ```1```.

#### Attachments 配置 ####

# *Attachment全部板块* #

```
Attachment:
    Maxium_Stack_Amount: <Integer>
    Attachments_Which_Denies: <String>,<String>,<etc.>
    Attachment_Toggle: <Boolean>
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
    StatTrak:
        Only_Player_Kill: <Boolean>
    Extended_Clip:
        Increase_Capacity_Per_Clip: <Integer>
    Weight:
        Decrease_Weapon_Weight: <Double>
    Headshot:
        Increase_Damage: <Double>
        Potions_Affect: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Run_Command:
            Only_Player_Damage: <Boolean>
            Command: <String>,<String>,<etc.>
    Backstab:
        Increase_Damage: <Double>
        Potions_Affect: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Run_Command:
            Only_Player_Damage: <Boolean>
            Command: <String>,<String>,<etc.>
    Critical_Hit:
        Increase_Damage: <Double>
        Potions_Affect: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Run_Command:
            Only_Player_Damage: <Boolean>
            Command: <String>,<String>,<etc.>
    Hit:
        Life_Steal: <Double>
        Increase_Damage: <Double>
        Potions_Affect: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
        Run_Command:
            Only_Player_Damage: <Boolean>
            Command: <String>,<String>,<etc.>
    Rapid_Fire:
        Increase_Fire_Rate: <Double>
        Potions_Affect_Fire_Rate: <String>-<Integer>-<Integer>,<String>-<Integer>-<Integer>,<etc.>
    Spread:
        Potions_Affect_Spread: <String>-<Double>-<Integer>,<String>-<Double>-<Integer>,<etc.>
        Decrease_Spread_While_Not_Touching_Ground: <Double>
        Decrease_Spread_While_Sprinting: <Double>
        Decrease_Spread_While_Sneaking: <Double>
        Decrease_Spread_While_Zooming: <Double>
        Decrease_Spread_While_Standing_Or_Walking: <Double>
    Custom_Spread:
        Potions_Affect_Spread: <String>-<Double>-<Integer>,<String>-<Double>-<Integer>,<etc.>
        Decrease_Y_Spread_While_Not_Touching_Ground: <Double>
        Decrease_ZX_Spread_While_Not_Touching_Ground: <Double>
        Decrease_Y_Spread_While_Sprinting: <Double>
        Decrease_ZX_Spread_While_Sprinting: <Double>
        Decrease_Y_Spread_While_Sneaking: <Double>
        Decrease_ZX_Spread_While_Sneaking: <Double>
        Decrease_Y_Spread_While_Zooming: <Double>
        Decrease_ZX_Spread_While_Zooming: <Double>
        Decrease_Y_Spread_While_Standing_Or_Walking: <Double>
        Decrease_ZX_Spread_While_Standing_Or_Walking: <Double>
    Silencer:
        Hide_Trails: <Boolean>
        Reduce_Sound_Volume: <Double>
        Change_Sounds: <String>
        Reduce_Damage: <Double>
        Multiply_Projectile_Speed: <Double>
    Scope:
        Increase_Zoom: <Integer>
        Night_Vision: <Boolean>
        Scope_Affect_Fire_Rate: <Integer>
    Incendiary:
        Incendiary_Time: <Integer>
    Attachment:
        CS_Attachment: <String>
    Reload:
        Change_Reload_Duration: <Integer>
        Change_Reload_Sounds: <String>
        Run_Command:
            Reload: <String>,<String>,<etc.>
            Reload_Complete: <String>,<String>,<etc.>
    Camera_Recoil:
        Decrease_Upwards:
            Minium: <Double>
            Maxium: <Double>
        Decrease_Sideways:
            Minium: <Double>
            Maxium: <Double>
    Explode:
        Weapon_Used_For_Explosion: <String>
        Explosion_Trigger: <String>
    Kill:
        Only_Player_Kills: <Boolean>
        Run_Command: <String>,<String>,<etc.>
    Shoot:
        Run_Command: <String>,<String>,<etc.>
    Soulbound:
        Enable: <Boolean>
        Allow_Owner_Change: <Boolean>
    Crafting:
        Amount: <Integer>
        Shaped_Recipe: <Boolean>
        Recipe: <String>
    Item:
        Item_Type: <String>:<Byte>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

## *PROJECTILE_CONTROL* ##

点击 [此处](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#projectile_control) 如果你想使用【弹射物控制】配件。
注意: 切勿让武器拥有多种该类型配件.  

## *HOMING_PROJECTILES* ##

点击 [此处](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#homing_projectiles) 如果你想使用【巡航导弹】配件。
注意: 切勿让武器拥有多种该类型配件.  

## *BOUNCING_PROJECTILES* ##

点击 [此处](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#bouncing_projectiles) 如果你想使用【弹射】配件。
注意: 切勿让武器拥有多种该类型配件.   

## *STATTRAK* ##

【击杀统计】配件

注意: 切勿让武器拥有多种该类型配件.  

## *EXTENDED_CLIP* ##

如果要使用【扩展弹夹】配件,武器需要启用
[弹药](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#ammo) 板块.
注意: 此种配件可和同类型配件效果堆叠.  

## *WEIGHT* ##

同样,如果需要使用【重量】则需启用 
[武器重量](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%89%8B%E6%8C%81%E7%89%B9%E6%80%A7(Held)#weapon_weight) 板块.
例子:某武器的重量 ```Weapon_Weight``` 为 ```-0.03```. 玩家安装了重量 ```Decrease_Weapon_Weight``` 为 ```0.01``` 的配件,最后 武器的重量将变为 ```-0.02```.  
注意: 此种配件可和同类型配件效果堆叠.  

## *HEADSHOT* ##

关于 ```Run_Command``` 可从
[攻击(Damage)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#run_command) 中借鉴。
```Run_Command``` 也可以和同类型配件效果堆叠  

如要使用【爆头】配件,武器需要开启[爆头](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-headshots-)板块.  
注意: 此种配件可和同类型配件效果堆叠.  
注: 关于药水对爆头伤害的影响请点击[此处](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#potions_affect) 查询。 

## *BACKSTAB* ##

关于 ```Run_Command``` 可从
[攻击(Damage)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#run_command) 中借鉴。
```Run_Command``` 也可以和同类型配件效果堆叠。

如要使用【背击】配件,武器需要开启[背击](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-backstabs-) 板块.  
注意: 此种配件可和同类型配件效果堆叠.  
注: 关于药水对背击伤害的影响请点击[此处](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#potions_affect)查询。  

## *CRITICAL_HIT* ##

关于 ```Run_Command``` 可从
[攻击(Damage)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#run_command) 中借鉴。```Run_Command``` 
也可以和同类型配件堆叠。

如要使用【暴击】配件,武器需要开启[暴击](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-critical-hits-)板块。
注意: 此种配件可和同类型配件效果堆叠。  
注: 关于药水对暴击伤害的影响请点击[这里](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#potions_affect) 查询。

## *HIT* ##

关于 ```Run_Command``` 可从
[攻击(Damage)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#run_command) 中借鉴。
```Run_Command``` 也可以和同类型配件堆叠。  

注意: 此种【攻击】配件可和同类型配件效果堆叠.
注: 这种配件会影响所有由CrackShot插件造成的伤害 (爆炸, 激光, 弹射物).  
注: 关于药水对该种伤害的影响请点击[这里](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%94%BB%E5%87%BB(Damage)#potions_affect) 查询。

## *INCENDIARY* ##

```Incendiary_Time``` 将决定被装有此【燃烧弹】配件类型的武器攻击的敌人的燃烧时间。 

注意: 此种配件可和同类型配件效果堆叠。

## *ATTACHMENT_TOGGLE* ##

点击 [这里](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E9%85%8D%E4%BB%B6(Attachments)#disable_using_cs_attachment_without_csp_attachment) 如果你想使用【模式切换】配件。  
注: 如果一个武器装有多个该种配件,也不会有问题。但是并不建议你这么做，玩家拥有两种射击模式互相切换就已经足够了.  

## *ATTACHMENT* ##

此种【射击模式】配件可使玩家安装改变射击模式的配件时替代他们原有的射击模式至配件设定的模式。

没看明白？举个例子： 枪械 ```Carbine``` 有着默认的CrackShot配件名为 ```Grenade_Laucnher```.此时玩家安装了配件```Attachment``` 并且“Attachment”的射击模式 ```CS_Attachment``` 是```Bouncing_Gun```.之后玩家的射击模式始终为  ```Bouncing_Gun``` 射击配件 而再不是 ```Grenade_Launcher```。

注意: 切勿让武器拥有多种该类型配件。

## *RAPID_FIRE* ##

【快速射击】配件

注意: 切勿使射击频率超过 ```16``` 或低于 ```1```。如果这样做CrackShotPlus将会自动将其改为 1～16 之间。
 
注意: 此种配件可和同类型配件效果堆叠。 
 
注: 关于药水对射击频率的影响请点击 [这里](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#potions_affect_fire_rate) 查询。

## *SPREAD* ##

注意: 此种配件可和同类型配件效果堆叠。
  
注意: 此种配件只会影响CrackShot插件的bullet_spread（子弹分散），而不会对CrackShotPlus的自定义bullet_spread起作用。

注: 关于药水对子弹分散的影响请点击 [这里](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#potions_affect_spread) 查询。

## *CUSTOM_SPREAD* ##

注意: 此种配件可和同类型配件效果堆叠。  
注意: 此种配件只会影响CrackShotPlus的自定义bullet_spread，而不会对CrackShot插件的bullet_spread起作用。  
注: 关于药水对子弹分散的影响请点击 [这里](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#potions_affect_spread) 查询 

## *SILENCER* ##

【消音器】配件

注意: 此种配件可和同类型配件效果堆叠。  
提示: 支持自定义音效sounds。  
注: ```Multiply_Projectile_Speed``` 该项默认值为1.0。举例说明如果配件有 ```Multiply_Projectile_Speed: 0.3``` 那么子弹速度将会 增加为 ```1.3```(子弹会变得更快)。如果 ```Multiply_Projectile_Speed``` 为 ```-0.4``` 那么子弹的速度将会变为 ```0.6```(子弹变得更慢)。  
提示: 使用 ```Change_Sounds``` 可改变射击声音为自定义。不使用则射击声音变为CrackShot所配置的音效。 [由此](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#customizable-sounds-) 查看音效系统。  

## *SCOPE* ##

【瞄准镜】配件

注: 关于开镜对射击频率的影响请点击[这里](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E7%9E%84%E5%87%86%E9%95%9C(Scope)#scope_affect_fire_rate)查询。
 
注意: 此种配件可和同类型配件效果堆叠。  

## *RELOAD* ##

关于 ```Reload``` 和 ```Reload_Complete``` 可借鉴于 [装填(Reload)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E8%A3%85%E5%A1%AB(Reload)#reload_run_command)。同样 ```Reload``` 和```Reload_Complete``` 可和同类型配件效果堆叠。  

提示: 支持自定义音效。
  
提示: 使用 ```Change_Sounds``` 可改变射击声音为自定义。不使用则射击声音变为CrackShot所配置的音效。[由此](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#customizable-sounds-) 查看音效系统。
  
注意: 切勿让武器拥有多种该类型配件，如果这样做只有最后安装的配件会生效。  

## *CAMERA_RECOIL* ##
【视角摇晃】配件

注意: 此种配件可和同类型配件效果堆叠。  

## *EXPLODE* ##

```Weapon_Used_For_Explosion``` 该项用来决定武器是否为爆炸物。  
```Explosion_Trigger``` 触发爆炸有以下几种方式 ```BOTH（两者）```, ```HIT_BLOCK（击中方块）``` or ```DAMAGE（攻击实体）```.  
注意: ```HIT_BLOCK``` 不是一直有效的,甚至在攻击目标之后击中方块仍然能引发爆炸。
  
注意: 切勿让武器拥有多种该类型配件，如果这样做只有最后安装的配件会生效。

## *KILL* ##

可向 [击杀(Kill)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%87%BB%E6%9D%80(Kill)#command) 借鉴。
  
注意: 此种配件可和同类型配件效果堆叠。  

## *SHOOT* ##

可向 [射击(Shoot)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#shoot_run_command) 借鉴。
 
注意: 此种配件可和同类型配件效果堆叠。 

## *Soulbound* ##

可向 [手持特性(Held)](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%89%8B%E6%8C%81%E7%89%B9%E6%80%A7(Held)#soulbound) 借鉴。
 
注意: 切勿让武器拥有多种该类型配件，如果这样做只有最后安装的配件会生效。  