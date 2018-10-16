## 配置Item
**Item提供丰富的自定义属性, 通过这些属性你可以更好地控制启动项的行为**
### Item类型
类型本应由`Type`属性控制, 但在设计开发过程中, `Key`起到了大多数控制作用, 目前Item在以下情况下有不同作用:
- 如果Item下还有子节点, 那么QuickRun会生成一个目录, `Key`默认以`#`开头, 名称为`Name`属性值, 按下按钮会跳转到此目录;
- 如果Item的类型为`BackButton`, 则会生成一个按钮跳到上级目录(实际上是将`Key`设为上级目录的`Key`);
- 如果手动设定Item的`Key`以`#`开头, 会生成和上述两项本质相同的跳转按钮, 按下会跳转至指定目录下;
- 如果手动设定Item的`Key`以`$`开头, 则Item会调用插件插件功能;
- 如果Item不满足上述状况且指定了`Uri`属性, 就会是通常的启动按钮了.
### 基本属性
`Name` 就是名字啦, 生成按钮时会显示的名字, 默认值`Node`

`Type` 定义了Item的类型, 默认为`Uri`, 目前只有返回按钮时才需要手动将其设定为`BackButton`

`Key` 作为Item的关键字, 分为目录(以`#`开头), 插件按钮(以`$`开头), 启动按钮.
目录和启动按钮可以自动生成, 一般不需要手动设定.

### 启动按钮属性
> ItemType.Uri实际上是简化版的ItemType.Process, 在启动时会根据相关属性初始化`ProcessStartInfo`

`Uri` 启动链接, 实际转化为ProcessStartInfo.FileName

`Arguments` 启动参数

`Admin` 是否以管理员权限启动, 默认为`false`.
适用于启动可执行文件, 如果设为`true`会以`RunAs`谓词启动程序

### 插件按钮属性
`Plugin` 指定要加载的插件路径, 一般为**程序集名称**

> 实际上Item指定了Plugin也不一定是插件按钮, 只有设置以`$`开头的`Key`才有效; 另外相同的程序集只需要设定一次`Plugin`即可, 所以通常会在目录Item或者隐藏(Enabled=false)的Item下设置`Plugin`

### 按钮行为和样式属性
`Enabled` 设为`false`可以隐藏按钮, 如果有子项, 不影响子项的生成.

`AllowDrop` 设为`true`可以允许拖拽数据至按钮上

`StayOpen` 启动按钮后QuickRun会隐藏, 将其设为`true`可以保持显示状态

`Style` 设置按钮样式, 其值由样式文件`styles.xaml`定义

## Item配置示例
程序内置的配置文件, 可供参考

```xml
<!-- design.xml -->
<?xml version="1.0" encoding="utf-8"?>
<Item>
  <!-- 目录, 同时加载QuickRun扩展插件 -->
  <Item Name="QuickRun选项" Plugin="QuickRun.Extension">
    <!-- 启动程序 -->
    <Item Name="打开编辑器" Uri="QuickRun.Setting.exe"/>
    <!-- 通过文件资源管理器打开目录 -->
    <Item Name="打开AppData目录" Uri="%APPDATA%\QuickRun\" />
    <!-- 通过浏览器打开页面 -->
    <Item Name="Github页面" Uri="https://github.com/Zaeworks/QuickRun" />
    <!-- 设置Key以调用插件功能 -->
    <Item Name="导出样式模板" Key="$ExportStyle"/>
    <Item Name="导出配置模板" Key="$ExportDesign"/>
    <Item Name="设置开机启动" Key="$SetStartup"/>
    <!-- 将Type设为BackButton, 返回上一层 -->
    <Item Name="Back" Type="BackButton" />
  </Item>
</Item>
```

## Item属性一览
这里列举了Item类型的属性, 默认值留空意为空字符串(`""`)

|属性名|类型|默认值|
|-|-|-|
|Name|string|`Node`|
|Type|ItemType|ItemType.Uri|
|Key|string||
|Uri|string||
|Arguments|string||
|Admin|bool|false|
|AllowDrop|bool|false|
|Enabled|bool|true|
|StayOpen|bool|false|
|Style|string|`Default`|
|Plugin|string||