## *配件使用* ##

每个配件都有它对应的载体--物品，而那个物品正是安装到主武器所需要的。我个人更偏向于添加合成配方来合成配件，留下某些不做。那些不需要做成可合成的配件就可以拿着武器输入```/attachment all```查看该武器的所有配件并把它们放入背包，然后制作管理员商店来出售他们。（方法不唯一，这里取的作者的意见。）

当你制定好你自己的获取配件方式之后就可以继续了。

所以，现在你的背包里面有了配件，接下来你要做的就是拿好你的武器，输入/attachment，就会出现一个3x9的GUI界面。将需要安装的配件放到第五格的空位,点击GUI中第三格（图标为石剑）的按钮即可安装。如果你想取消安装,请点击第七格（同为石剑）的按钮。 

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

若该项为 ```true``` 那么为了给武器安装配件就只能安装带有 ```Attachment_Toggle``` 选项为 ```true``` 的配件  

下面是带有此选项的附件例子。  
```
Attachment:
    Disable_Using_CS_Attachment_Without_CSP_Attachment: true
    Unable_To_Change_To_CS_Attachment_Message: "&7你需要添加榴弹发射器!&c!"
    Add_Attachment_GUI_Name: "&c- &7附件添加 &c-"
    Detach_Attachment_GUI_Name: "&c- &7配件拆除 &c-"
    Attachments: "榴弹发射器"
```

之后玩家需要给武器安装带有 ```Attachment_Toggle``` 选项为 true 的配件来替换现已安装的CS的配件。 

### Unable_To_Change_To_CS_Attachment_Message ###

玩家会收到这条信息当他们试图安装CrackShot配件并且武器中没有任何已安装的配件的 ```Attachment_Toggle``` 选项为 ```true```时.  
```Disable_Using_CS_Attachment_Without_CSP_Attachment``` 确保这项开启才能使用本项。  

### Add_Attachment_GUI_Name ###

决定配件安装GUI的名称。 
提示: 不要在同一个节点使用相同的名称。  
**TIP;** 你可以作出细微的、不易察觉的变动,例如把 ```Add_Attachment_GUI_Name: "&c- &7配件安装 &c-"``` 改为 ```Add_Attachment_GUI_Name: "&c&c- &7配件安装 &c-"```

### Detach_Attachment_GUI_Name ###

决定拆除配件GUI的名称.  
提示: 不要在同一个节点使用相同的名称。 
**TIP;** 你可以作出细微的、不易察觉的变动,例如把 ```Detach_Attachment_GUI_Name: "&c- &7拆除配件 &c-"``` 改为 ```Detach_Attachment_GUI_Name: "&c&c- &7拆除配件 &c-"```

### Attachments ###

决定哪些配件可以安装到武器.  
提示: 如果你想让一个武器拥有多个可安装配件请使用```,``` 隔开. 例子 ```Attachments: "Attachment1,Attachment2,Attachment3"```  
提示: 配件名在Attachments文件夹中获取.  

### Maxium_Amount_Of_Attachments ###

决定这把武器能安装配件的最大限额.

#### Attachments Folder ####

物品总是必要的载体.  
合成的工作原理和CS一样 [CrackShot](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#crafting):  
 * Amount = Quantity  
 * Shaped_Recipe = Shaped  
 * Recipe = Ingredients  

提示: 选项 ```Attachments_Which_Denies``` 用来禁止玩家安装在 ```Attachments_Which_Denies``` 列表里面的配件  
提示: ```Maxium_Stack_Amount``` 如果要堆叠完全相同的附件，则使用该项。默认可堆叠值为 ```1```.

#### Attachments Folder ####

# *配件模块列表* #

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

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#projectile_control) if you want to use this attachment.  
Note: Don't let weapons have multiple this kind of attachments.  

## *HOMING_PROJECTILES* ##

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#homing_projectiles) if you want to use this attachment.  
Note: Don't let weapons have multiple this kind of attachments.  

## *BOUNCING_PROJECTILES* ##

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#bouncing_projectiles) if you want to use this attachment.  
Note: Don't let weapons have multiple this kind of attachments.  

## *STATTRAK* ##

Note: Don't let weapons have multiple this kind of attachments.  

## *EXTENDED_CLIP* ##

If using extended clip attachment weapon needs to have [ammo](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#ammo) enabled.
Note: This attachment stacks with other same kind of attachments.  

## *WEIGHT* ##

If using weight attachment weapon needs to have [weapon weight](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Held-features#weapon_weight) also.
For example weapon's ```Weapon_Weight``` is ```-0.03```. Player adds weight attachment to weapon which ```Decrease_Weapon_Weight``` is ```0.01``` then weapon's weight will be ```-0.02```.  
Note: This attachment stacks with other same kind of attachments.  

## *HEADSHOT* ##

For ```Run_Command``` take example from [damage features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#run_command). Also ```Run_Command``` can stack with attachments  

If using headshot attachment weapon needs to have [headshots](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-headshots-) enabled.  
Note: This attachment stacks with other same kind of attachments.  
Note: For potions affect headshot check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#potions_affect)  

## *BACKSTAB* ##

For ```Run_Command``` take example from [damage features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#run_command). Also ```Run_Command``` can stack with attachments  

If using backstab attachment weapon needs to have [backstabs](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-backstabs-) enabled.  
Note: This attachment stacks with other same kind of attachments.  
Note: For potions affect backstab check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#potions_affect)  

## *CRITICAL_HIT* ##

For ```Run_Command``` take example from [damage features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#run_command). Also ```Run_Command``` can stack with attachments  

If using critical hit attachment weapon needs to have [critical hits](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#-critical-hits-) enabled.  
Note: This attachment stacks with other same kind of attachments.  
Note: For potions affect critical hit check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#potions_affect)  

## *HIT* ##

For ```Run_Command``` take example from [damage features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#run_command). Also ```Run_Command``` can stack with attachments  

Note: This attachment stacks with other same kind of attachments.  
Note: This attachment affects all kind of damage cause by CrackShot (explosions, energy, projectiles).  
Note: For potions affect hit check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Damage-features#potions_affect)  

## *INCENDIARY* ##

```Incendiary_Time``` determines how long enemies will burn after getting hurt from weapon which has this kind of attachment.  
Note: This attachment stacks with other same kind of attachments.  

## *ATTACHMENT_TOGGLE* ##

Check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Attachments-feature#disable_using_cs_attachment_without_csp_attachment) if you want to use this attachment.  
Note: If weapon has many this kind of attachments, it doesn't matter, but it isn't recommended to let weapons have multiple this kind of attachments. One is already enough to let players change to CrackShot attachment.  

## *ATTACHMENT* ##

This attachment lets players add attachment which changes their CrackShot attachment to other CrackShot attachment.  
For example weapon ```Carbine``` has by default attachment from CrackShot named ```Grenade_Laucnher```. Player adds attachment ```Attachment``` and that attachment's ```CS_Attachment``` is ```Bouncing_Gun```. After that whenever player changes to CrackShot attachment its ```Bouncing_Gun``` and not ```Grenade_Launcher``` anymore.  
Note: Don't let weapons have multiple this kind of attachments  

## *RAPID_FIRE* ##

Note: Don't let fire rate go above ```16``` or below ```1```. If it goes CrackShotPlus changes it automatically to 1 or 16 though.  
Note: This attachment stacks with other same kind of attachments.  
Note: For potions affect fire rate check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#potions_affect_fire_rate)  

## *SPREAD* ##

Note: This attachment stacks with other same kind of attachments.  
Note: This attachment affects only to CrackShot's bullet spread, not CrackShotPlus's custom bullet spread.  
Note: For potions affect spread check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features/#potions_affect_spread)  

## *CUSTOM_SPREAD* ##

Note: This attachment stacks with other same kind of attachments.  
Note: This attachment affects CrackShotPlus's custom bullet spread, not CrackShot's bullet spread.  
Note: For potions affect spread check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features/#potions_affect_spread)  

## *SILENCER* ##

Note: This attachment stacks with other same kind of attachments.  
Note: Supports custom sounds also.  
Note: ```Multiply_Projectile_Speed``` is always by default 1.0. For example if attachment has ```Multiply_Projectile_Speed: 0.3``` then projectile speed will be multiplied with ```1.3```(projectile goes faster) and if ```Multiply_Projectile_Speed``` is ```-0.4``` then projectile speed will be multiplied with ```0.6```(projectile goes slower).  
Note: ```Change_Sounds``` changes custom shoot sound if used else it uses CrackShot [own](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#customizable-sounds-) sound playing system.  

## *SCOPE* ##

Note: For scope affect fire rate check [this](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Scope-features#scope_affect_fire_rate)  
Note: This attachment stacks with other same kind of attachments.  

## *RELOAD* ##

For ```Reload``` and ```Reload_Complete``` take example from [reload features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Reload-features#reload_run_command). Also ```Reload``` and ```Reload_Complete``` can stack with attachments  

Note: Supports custom sounds also.  
Note: ```Change_Reload_Sounds``` changes custom reload sound if used else it uses CrackShot [own](https://github.com/Shampaggon/CrackShot/wiki/The-Complete-Guide-to-CrackShot#customizable-sounds-) sound playing system.  
Note: Don't let weapons have multiple this kind of attachments and if you do only last added this kind of attachment will work.  

## *CAMERA_RECOIL* ##

Note: This attachment stacks with other same kind of attachments.  

## *EXPLODE* ##

```Weapon_Used_For_Explosion``` determines which weapon is used to create the explosion.  
```Explosion_Trigger``` has to be one of these ```BOTH```, ```HIT_BLOCK``` or ```DAMAGE```.  
Note: ```HIT_BLOCK``` doesn't always work, even after damaging victim hit block even can still be triggered  
Note: Don't let weapons have multiple this kind of attachments and if you do only last added this kind of attachment will work.  

## *KILL* ##

Take example from [kill features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Kill-features#command)  
Note: This attachment stacks with other same kind of attachments.  

## *SHOOT* ##

Take example from [shoot features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Shoot-features#shoot_run_command)  
Note: This attachment stacks with other same kind of attachments.  

## *Soulbound* ##

Take example from [held features](https://github.com/DeeCaaD/CrackShotPlus_V2/wiki/Guide-for-using-Held-features#soulbound)  
Note: Don't let weapons have multiple this kind of attachments and if you do only last added this kind of attachment will work.  