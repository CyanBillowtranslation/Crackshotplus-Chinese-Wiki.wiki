## --应用配件

  每个配件都有它对应的载体--物品，而那个物品正是安装到主武器所需要的。我个人更偏向于添加合成配方来合成配件，留下某些不做。那些不需要做成可合成的配件就可以拿着武器输入`/attachment all`查看该武器的所有配件并把它们放入背包，然后制作管理员商店来出售他们。（方法不唯一，这里取的作者的意见。）

当你制定好你自己的获取配件方式之后就可以继续了。

所以，现在你的背包里面有了配件，接下来你要做的就是拿好你的武器，输入`/attachment`，就会出现一个3x9的GUI界面。将需要安装的配件放到第五格的空位,点击GUI中第三格（图标为石剑）的按钮即可安装。如果你想取消安装,请点击第七格（同为石剑）的按钮。

## --配置文件

`    Attachment:
        Disable_Using_CS_Attachment_Without_CSP_Attachment: <Boolean>
        Unable_To_Change_To_CS_Attachment_Message: <String>
        Add_Attachment_GUI_Name: <String>
        Detach_Attachment_GUI_Name: <String>
        Attachments: <String>,<etc.>
        Maxium_Amount_Of_Attachments: <Integer>`

### Disable_Using_CS_Attachment_Without_CSP_Attachment
If true then weapon needs attachment which Attachment_Toggle is true in order to change to the attachment.

Example weapon which has this kind of configuration for attachments.



