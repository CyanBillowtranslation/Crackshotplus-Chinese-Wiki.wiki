```
    Held:
        Custom_Held_Sound: <String>-<Double>-<Double>,<etc.>
        Weapon_Weight: <Double>
        Hide_Attributes: <Boolean>
        Update_Lore:
            Use_One_Line_For_Attachments: <Boolean>
            Maxium_Attachments_Per_Line: <Integer>
            New_Line_Format: <String>
            Lore:
            - <String>
            - <etc.>
        Copy_Weapon_To_Off_Hand: <Boolean>
        Soulbound:
            Enable: <Boolean>
            Allow_Owner_Change: <Boolean>
        Held_Particle:
            Particle: <String>
            Shape: <String>
```

### Custom_Held_Sound ###

在玩家持有武器时在他站立的位置播放制定音效。  
格式: ```<音效名>,<音量>,<音高>```  

### Weapon_Weight ###

设置武器的重量。 
提示: 建议数值保持在 ```0.03``` 到 ```-0.03``` 之间。

### Hide_Attributes ###

决定是否隐藏武器的属性，如“无法破坏”等标签。  

### Update_Lore ###

取材于 ```AK-47```:
```
        Update_Lore:
            Use_One_Line_For_Attachments: false
            Maxium_Attachments_Per_Line: 2
            New_Line_Format: "&7✴   &c➣ &7#ATTACHMENTS#"
            Lore:
            - "&7✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴  "
            - "&7✴ &c➣ &7Attachments #ATTACHMENTS#"
            - "&7✴ &c➣ &7Skin &c⟹ &7#SKIN#"
            #- "&7✴ &c➣ &7StatTrak &c⟹ &7#STATTRAK#"
            - "&7✴ &c➣ &7#DAMAGE# &c&l⟸&r &7Damage"
            - "&7✴ &c➣ &7#WEIGHT# &c&l⟸&r &7Weight"
            #- "&7✴ &c➣ &7#SPREAD# &c&l⟸&r &7Spread"
            - "&7✴ &c➣ &7#PROJECTILE_SPEED# &c&l⟸&r &7Projectile Speed"
            - "&7✴ &c➣ &7#RELOAD_DURATION# &c&l⟸&r &7Reload Duration"
            - "&7✴ &c➣ &7#RELOAD_AMOUNT# &c&l⟸&r &7Reload Amount"
            #- "&7✴ &c➣ &7#EXPLOSION_RADIUS# &c&l⟸&r &7Explosion Radius"
            - "&7✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴ ✴  "
```

给武器设置自动更新的介绍文字。 
这段文字会在玩家持有武器时、安装/改装```皮肤、配件、弹道粒子、装弹条```时以及击杀记录更新时显示。

提示: 在此节点中你可能会用到[变量](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%8F%98%E9%87%8F(Variables-are-used-with-update-lore))。 

Tip: 兼容 PlaceholderAPI。 

### Copy_Weapon_To_Off_Hand ###

若该项为 true 武器会在玩家持有时被复制到副手。 推荐配合[Require Both Hands](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E5%B0%84%E5%87%BB(Shoot)#require_both_hands)使用。
 
注: 如果玩家的副手已持有物品则不会复制。
  
Tip: 用于双持武器。可向插件自带枪械Desert Eagle借鉴。

### Soulbound ###

若该项的 ```Enable``` 为 ```true``` 那么在玩家死后如果他的背包中有这把武器，武器不会掉落并且会在重生时回到玩家背包。
注: 主手持有该武器时灵魂绑定会更新。  
注: 若 ```Allow_Owner_Change``` 为 ```true``` 那么武器的主人会在另一个玩家用鼠标点击武器后改变。

### Held_Particle ###

设置武器手持时给予持有者粒子特效。 

```Particle:``` 设置显示的粒子,如 ```Particle: "FLAME"```

```Shape:``` 设置特效的形状,当前可用的形状有三种。

1.环形圈 ```multi_circle```
![](https://i.loli.net/2019/03/02/5c7a1ec55ae37.png)

2.魔法阵 ```weird_circles```
![](https://i.loli.net/2019/03/02/5c7a1f20687fa.png)

2.三环路 ```multi_position_circles```
![](https://i.loli.net/2019/03/02/5c7a1f79b112a.png)