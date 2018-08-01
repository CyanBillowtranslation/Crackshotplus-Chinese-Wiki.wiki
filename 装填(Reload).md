```
    Reload:
        Custom_Pre_Reload_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Reload_Sound: <String>-<Double>-<Double>,<etc.>
        Custom_Reload_Complete_Sound: <String>-<Double>-<Double>,<etc.>
        Reload_Skin: <Boolean>
        Reload_Run_Command: <String>,<String>,<etc.>
        Reload_Complete_Run_Command: <String>,<String>,<etc.>
        Reload_All_Similar_Weapons_In_Inventory: <Boolean>
        Visual_Reload:
            Default_Visual_Reload: <String>
            Visual_Reload: <String>
```

### Custom_Pre_Reload_Sound ###

在玩家装弹时播放制定音效（优先）。
格式: ```<音效名>,<音量>,<音高>```  

### Custom_Reload_Sound ###

在玩家装弹时播放制定音效。
格式: ```<Sound>,<Volume>,<Pitch>```  

### Custom_Reload_Complete_Sound ###

在玩家装弹完毕时播放制定音效。
格式: ```<Sound>,<Volume>,<Pitch>```  

### Reload_Skin ###

若该项为 ```true``` 武器的皮肤会在装弹时改变。  

注意: 将从Skin文件中取用皮肤 ```(WeaponTitle)_(Skin)_Reload``` 的附加值（Durability）。

例如: 玩家使用武器 ```Hunting``` 开镜，该枪使用皮肤 ```Blue```,则CSP将从skin文件里的 ```Hunting_Blue_Reload``` 中获取附加值以改变武器皮肤。

### Reload_Run_Command ###

在玩家装弹时使其或后台执行指令。
提示: 使用 #P# (装弹者) 或 #C# (后台) 开头以确立执行者。
Note:  
 * ```#PLAYER#``` 指代正在装弹的玩家名。 
 * ```#WEAPON#``` 指代正在装弹的武器。  

### Reload_Complete_Run_Command ###

提示: 使用 #P# (装弹者) 或 #C# (后台) 开头以确立执行者。
Note:  
 * ```#PLAYER#``` 指代装弹结束的玩家名。 
 * ```#WEAPON#``` 指代装弹完成的武器。  

### Reload_All_Similar_Weapons_In_Inventory ###

若该项为 ```true``` 则所有在玩家背包里并拥有相同名称的武器会在任意一把该武器装弹完毕后全部装填完毕。从原理上说，该项只是把装弹完成的那把武器的名称复制给背包中其他的同类型武器。  
注意: 不支持安装了扩展弹夹配件或消耗弹药的枪支！ 

### Visual_Reload ###

 * Default_Visual_Reload
   * 设置武器的基础装弹条。 
   * 提示: 装弹条的名称要填写visualreload文件夹内的名称。

 * Visual_Reload
   * 设置武器的装弹条(可设多项)  

#### VisualReload文件 ####

```
VisualReload:
    Left_Color: <String>
    Right_Color: <String>
    Symbol: <String>
    Symbol_Amount: <Integer>
    Reload_Message:
        Action_Bar: <String>
        Title: <String>
        Subtitle: <String>
        Exp: <Boolean>
        Exp_Level: <Boolean>
        Boss_Bar:
            Progress: <Boolean>
            Title: <String>
            Settings:
                Color: <String>
                Style: <String>
    Reload_Complete_Message:
        Action_Bar: <String>
        Title: <String>
        Subtitle: <String>
        Boss_Bar:
            Title: <String>
            Settings:
                Time: <Integer>
                Color: <String>
                Style: <String>
    Item:
        Item_Type: <String>:<BYTE>
        Item_Name: <String>
        Item_Lore:
        - <String>
        - <etc.>
        Item_Durability: <Integer>
```

这是一个枪械可使用的装弹条范例。 
```Left_Color```, ```Right_Color```, ```Symbol```, ```Symbol_Amount``` 为 ```Action_Bar```, ```Title```, ```Subtitle``` 和 ```Boss_Bar.Title``` 的必选项。  
注意:
 * 若 ```Exp``` 为 true 则装弹条将会在经验进度条上显示。  
 * 若 ```Exp_Level``` 为 true 则装弹条将会在经验等级上显示。  
 * 若 ```Boss_Bar.Progress``` 为 true 则装弹条将会在boss血条中动态显示。（类似公告）  

 * Boss_Bar Settings
   * Time (完成所需时长)
     * 设置boss血条存在的时长（刻-ticks）。
     * 提示: 建议不要超过```60``` ticks。
   * ```Color``` 选项可以下列中的一种 ```BLUE```, ```GREEN```, ```PINK```, ```PURPLE```, ```RED```, ```WHITE``` 或 ```YELLOW```.

   * ```Style``` 选项可为下列中的一种
     * ```SEGMENTED_10```
       * 将boss血条分为10等份。
     * ```SEGMENTED_12```
       * 将boss血条分为12等份。
     * ```SEGMENTED_20```
       * 将boss血条分为20等份。
     * ```SEGMENTED_6```
       * 将boss血条分为6等份。
     * ```SOLID```
       * 将boss血条设为一个整体。

在 ```Reload_Message``` 中可使用以下变量:  
 * ```#WEAPON#``` 指代武器名
 * ```#BAR#``` 指代你设置的符号```Symbol```,符号数量 ```Symbol_Amount``` 等等。
 * ```#TIME#``` 指代剩余装弹时长。

在 ```Reload_Complete_Message``` 中可使用以下变量:
 * ```#WEAPON#``` 指代武器名

万用例子:
```
Random:
    Left_Color: "&7"
    Right_Color: "&c"
    Symbol: "░"
    Symbol_Amount: 7
    Reload_Message:
        Action_Bar: "&7Reloading... #BAR# &7#TIME#s"
        Title: "&7Reloading... #BAR# &7#TIME#s"
        Subtitle: "&7Reloading... #BAR# &7#TIME#s"
        Exp: true
        Exp_Level: true
        Boss_Bar:
            Progress: true
            Title: "&7Reloading... #BAR# &7#TIME#s"
            Settings:
                Color: "RED"
                Style: "SEGMENTED_20"
    Reload_Complete_Message:
        Action_Bar: "&7Reload completed&c!"
        Title: "&7Reload completed&c!"
        Subtitle: "&7Reload completed&c!"
        Boss_Bar:
            Title: "&7Reload completed&c!"
            Settings:
                Time: 20
                Color: "WHITE"
                Style: "SEGMENTED_20"
    Item:
        Item_Type: "SHEARS"
        Item_Name: "&7Rel&coad"
        Item_Lore:
        - "&7Stats&c:"
        - "&c- &7Reload colors &c- &7this &7and &cthis"
```

Item节点只在启用GUI选择装弹条时有效且必要。