```
    Kill:
        Command:
            Only_Player_Kills: <Boolean>
            Run_Command: <String>,<String>,<etc.>
        StatTrak:
            Only_Player_Kill: <Boolean>
        Title_And_Subtitle:
            Only_Player_Kill: <Boolean>
            Title: <String>
            Subtitle: <String>
        Custom_Sounds:
            Shooter_Location: <String>-<Double>-<Double>,<etc.>
            Victim_Location: <String>-<Double>-<Double>,<etc.>
        Killfeed:
            Only_Player_Kills: <Boolean>
            Title: <String>
            Time: <Integer>
            Bar:
                Color: <String>
                Style: <String>
```

### Command ###  

 * Only_Player_Kills  
   * 若该项为 ```true``` 则 ```Run_Command``` （运行指令）只会在击杀玩家后奏效。

#### **Run_Command** ####  
【运行指令】

让被害者、杀手或后台在杀手击杀被害者时运行指令。  
提示: 使用 #V# (被害者), #K# (杀手) 或 #C# (后台) 开头以确立执行者。 

提示:  
 * ```#KILLED#``` 指代被害者的名字。
 * ```#KILLER#``` 指代杀手的名字
 * ```#WEAPON#``` 指代杀手所用的凶器名。

下面是使 **console** （后台）运行让杀手获得```苹果```被害者吔```土```指令的例子。
```
Run_Command: "#C#minecraft:give #KILLER# minecraft:apple 1,#C#minecraft:give #KILLED# minecraft:dirt 1"  
```

下面是使 **killer** （杀手）运行发送给被害者信息的指令以及使 ```victim``` （被害者）运行发送给杀手信息的指令的例子。
```
Run_Command: "#K#minecraft:tell #KILLED# 你的屎兆星在天上闪烁！,#V#minecraft:tell #KILLER# 你杀死了我。"  
```

### StatTrak ###
【击杀记录】

 * Only_Player_Kill
   * 若该项为 ```true``` 则只有击杀玩家会被计入击杀数据中。
   * 提示: 使用[Update_Lore](https://github.com/CyanBillowtranslation/Crackshotplus-Chinese-Wiki/wiki/%E6%89%8B%E6%8C%81%E7%89%B9%E6%80%A7(Held)#update_lore)并将 #STATTRAK# 变量放入其中，玩家随时可以看到他们的击杀点数。
			
### Title_And_Subtitle ###
【中央标题信息】

 * Only_Player_Kill
   * 若该项为 ```true``` 则标题和（或）副标题信息只会在击杀玩家后显示。
 * Title
   * 设置击杀时的标题信息。
   * 提示:
     * ```#KILLED#``` 指代被害者的名字。
     * ```#KILLER#``` 指代杀手的名字。
 * Subtitle
   * 设置击杀时的副标题信息。
   * 提示:
     * ```#KILLED#``` 指代被害者的名字。
     * ```#KILLER#``` 指代杀手的名字。
			
### Custom_Sounds ###
【制定音效】

 * Shooter_Location（射击位置）
   * 在射击者的位置播放制定音效。 
   * 格式: ```<音效名>,<音量>,<音高>```  
 * Victim_Location（被害者位置）
   * 在被害者的位置播放制定音效。
   * 格式: ```<Sound>,<Volume>,<Pitch>```  
### Killfeed ###
【击杀提示】

1.8版本不可用!  
注: 看见击杀提示需要权限 ```csp.see.killfeed```  

 * Only_Player_Kills
   * 若该项为 ```true``` 则击杀提示只在击杀玩家后显示。
   * 注: 建议设置此项为true来避免非预期的结果。
 * Title
   * Bossbar（Boss血条） 信息
   * 注: 不要在信息里添加空格。
    * 为了让信息显示在恰当的位置，它们会被自动填充上去
   * 提示:
     * ```#KILLED#``` 指代被害者的名字。
     * ```#KILLER#``` 指代杀手的名字。
 * Time
   * 设置boss血条存在的时间（单位：tick-刻，20刻=1秒）
   * 提示: 建议不要超过 ```60``` ticks.
 * Bar
   * 注意: 只有 ```Color: "WHITE"``` 和 ```Style: SEGMENTED_20``` 在自带的CSP材质包中是隐形的。
   * ```Color``` 可用 ```BLUE```, ```GREEN```, ```PINK```, ```PURPLE```, ```RED```, ```WHITE``` 或 ```YELLOW```.
   * ```Style``` 可用以下几种：
     * ```SEGMENTED_10```
       * 将boss血条划分为10等份。
     * ```SEGMENTED_12```
       * 将boss血条划分为12等份。
     * ```SEGMENTED_20```
       * 将boss血条划分为20等份。
     * ```SEGMENTED_6```
       * 将boss血条划分为6等份。
     * ```SOLID```
       * 将boss血条设为整体。