```
    Scope:
        Pumpkin_On_Zoom: <Boolean>
        Scope_Skin: <Boolean>
        Custom_Scope_Sound: <String>-<Double>-<Double>,<etc.>
        Fog: <Boolean>
        Scope_Affect_Fire_Rate: <Integer>
        Second_Zoom:
            Amount: <Integer>
            Fog: <Boolean>
            Night_Vision: <Boolean>
```

### Pumpkin_On_Zoom ###

若该项为 ```true``` 枪械开镜时南瓜会戴到玩家的头上。  
提示: 配合材质包可做出更加逼真的开镜效果。

### Scope_Skin ###

若该项为 ```true``` 在开镜时会改变武器的皮肤。  
提示: 附加值取自skins文件 ```(WeaponTitle)_(Skin)_Scope```.  
例如,玩家用一把狙击步枪(Hunting)开镜,Hunting拥有皮肤 ```Red``` ,然后CSP会从皮肤文件中为武器提取附加值 ```Hunting_Red_Scope```.

### Custom_Scope_Sound ###

开镜时在玩家位置播放制定音效。  
格式: ```<音效名>,<音量>,<音高>```  

### Fog ###

在玩家开镜时制作一层薄雾以防止玩家瞬狙。  

### Scope_Affect_Fire_Rate ###

设置开镜时对射击频率的影响。

提示: 开镜后的射击频率为 目前射击频率 + 改变率。所以若数值为 ```+ (正数)``` 那么射击频率会```增大```,反之若为``` - (负数)``` 那么射击频率会```减小```。

### Second_Zoom ###

二级瞄准镜: 当首瞄准镜聚焦时再次开镜以继续缩放。

 * Amount
   * 设置二级瞄准镜的倍数。
   * 注: 该数值应该高于 CrackShot 配置文件中的设置。
 * Fog
   * 在玩家开镜时制作一层薄雾以防止玩家闪狙。
 * Night_Vision
   * 若该项为 ```true``` 则在打开二级瞄准镜时给与玩家夜视效果。