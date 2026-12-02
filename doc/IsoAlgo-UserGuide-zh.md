# <img src="images/IsoAlgo.png" width=28 height=28 /> IsoAlgo 使用指南

## 简介

管道ISO图是工厂设计中管道在等轴测方向上的投影图，它描述了工厂管道系统的所有细节，包括管件的标准、规格、位置等各种信息，是管道施工和安装所必须的关键图纸。自动生成管道ISO图是工厂管道设计系统中必不可少的重要功能。

<center>
    <img src="images/IsoAlgo-1.0-006.png" /> <br> IsoAlgo 功能示意
</center>

`IsoAlgo`是图核科技公司自主研发的管道轴测图引擎piping `Iso`metric drawing generation `Algo`rithm的简称，读作`ISO阿狗`或`爱狗`。管道轴测图（单线图、ISO图）作为三维管道设计软件的最终交付物之一，自动生成管道ISO图是三维管道设计软件`PipeCAD`等的关键支持功能。`IsoAlgo`引擎兼容国际标杆`ISOGEN`的图形符号，全面支持`IDF/PCF`管道数据文件，内置高效的布局算法，攻克分图难题，提供丰富的配置选项，可以根据用户出图风格定制不同的出图样式。一键出图，出图速度快。

<center>
    <img src="images/IsoAlgo-1.0-001.png" /> <br> IsoAlgo 管道ISO图示例
</center>

## IsoAlgoCmd

通过使用`IsoAlgoCmd`程序来实现自动生成管道轴测图，`IsoAlgoCmd`除了生成轴测图以外，还可以合并两个DXF文件。通过命令行的方式，可以来批量出图或方便其他系统来调用IsoAlgo。为了方便用户使用IsoAlgo，也提供简单的用户界面。直接双击IsoAlgoCmd运行程序，会出现用户界面如下图所示：

<center>
    <img src="images/IsoAlgo-1.0-007.png" /> <br> IsoAlgo 用户界面
</center>

IsoAlgo用户界面的使用总共分为三步：
+ 设置选项文件：点击Set Option File按钮，选择IsoAlgo配置文件；
+ 设置管道文件：点击Set Piping File按钮，选择要出图的PCF/IDF文件；
+ 生成轴测图：点击Generate ISO按钮，生成管道ISO图。

如果想使用IsoAlgoCmd更多功能，可以使用命令行。通过输入运行参数`IsoAlgoCmd -h`显示程序用法如下：

```
========================================================
 ###                     #
  #    ####    ####     # #    #        ####    ####
  #   #       #    #   #   #   #       #    #  #    #
  #    ####   #    #  #     #  #       #       #    #
  #        #  #    #  #######  #       #  ###  #    #
  #   #    #  #    #  #     #  #       #    #  #    #
 ###   ####    ####   #     #  ######   ####    ####
========================================================
IsoAlgo - Piping Isometric drawing generation Algorithm.
Usage:
  IsoAlgoCmd [OPTION...]

  -p, --pipe Sample.pcf   PCF/IDF pipe data file name
  -o, --opt IsoAlgo.opt   Option file name
  -f, --frame A2.dxf      DWG frame file name
  -m, --merge Sample.dxf  Merged DWG file name
  -s, --skey              Export skey
  -v, --version           IsoAlgo version info
  -h, --help              Print usage
```

相关命令参数说明如下：
 * -p/--pipe: 指定PCF/IDF文件名；
 * -o/--opt: 指定出图配置文件名；
 * -f/--frame: 指定图框DXF文件名；
 * -m/--merge：指定需要合并的图纸DXF文件名；
 * -v/--version: 显示IsoAlgo版本信息；
 * -h/--help: 显示程序帮助信息。

> 注意：在指定相关文件名时，是包含路径的文件全名，最好不要有中文和空格。包括程序目录最好也是解压到没有空格和中文的文件夹中。

为了方便使用，可以通过批处理文件`IsoAlgo.bat`来快速运行程序：

```bat
rem 指定配置选项文件和PCF文件生成管道ISO图
IsoAlgoCmd -o %~dp0IsoAlgo.opt -p SampleIso.pcf

rem Generate isometric drawing from IDF file SampleIso.idf.
IsoAlgoCmd -o %~dp0IsoAlgo.opt -p SampleIso.idf

rem 将图框文件A2.dxf合并到图纸SampleIso.dxf文件中.
IsoAlgoCmd -f A2.dxf -m SampleIso.dxf
```


## 配置选项

IsoAlgo为了满足不同的出图风格，提供了丰富的配置选项，配置选项通过`json`文件来设置。通过配置选项，可以设置图纸大小，出图方式，图面样式，尺寸标注和图框文字等。

## 通用配置 General Options

通用配置用来设置是否输出系统时间及AutoCAD文字样式。

```json
    "DateFormat": 1, 
    "TextFont": "gbenor.shx",
    "BigFont": "gbcbig.shx",
    "DwgFrame": "A2.dwg", 
    "OutputPdf": true, 
    "ColourDwg": true, 
```

### 系统时间 DateFormat

IsoAlgo默认会在图签区域标记生成图纸的时间，若要关闭这个时间，可以将`DateFormat`设置为3。

<center>
    <img src="images/date_format.png" /> <br> 生成图纸时间
</center>

### AutoCAD字体设置

为了使生成的图纸中的文字内容符合国家制图标准，需要在AutoCAD中设置相应的字体。对于工程图中的西文字母、数字等使用`gbenor.shx`字体，对于中文文字使用`gbcbig.shx`字体。

<center>
    <img src="images/text_font.png" /> <br> 字体设置
</center>

如果要使用自定义的字体，可以设置`TextFont`和`BigFont`。如：

```json
    "TextFont": "txt.shx",
    "BigFont": "hztxt.shx",
```

### 图框设置 DwgFrame

通过外部参照的方式引入用记自定义图框，如果图框文件和图纸文件在相同的文件夹中，可以直接指定图框文件名，如 `A2.dwg`。如果图框文件与生成的图纸文件在不同的文件夹中，必须指定完整的文件名，如：`D:/DWG/A2.dwg`。

>注意：图框文件名中不要出现中文或空格。

### 输出PDF OutputPdf

设置是否输出PDF图纸文件，设置成true为输出PDF图纸文件。

### 彩色图纸 ColourDwg

是否输出彩色的PDF图纸文件，设置成false为输出黑白色的DXF、PDF图纸文件。当设置成彩色时，会根据管件材料的不同，将图纸上的管件用不同颜色进行区分。如不出材料的管件图形用红色表示等。

<center>
    <img src="images/colour.png" /> <br> 彩色图纸
</center>

## 自动分图 Splittting

长管线、复杂多管件管线出图时，内容直接超出A2/A3图纸范围，要么出图失败、要么只能手动拆分调图，反复改图耗时又费力，严重耽误项目进度。针对这一行业普遍痛点，管道轴测图引擎 IsoAlgo 正式完成自动分图功能升级，全面对标主流商用引擎能力，实现全程自动化、规范化智能分图，彻底解放设计师双手！

```json
    "Splitting": {
        "IgnoreSplitPoint": false
    }, 
```

IsoAlgo引擎默认为自动分图，所以先提供是否忽略文件中手工分图点Split Point选项，如果忽略手工分图点，则由IsoAlgo系统计算分图点；如果优先使用手工分图点，则会先用手工分图点进行分图，如果手工分图点已经满足出图要求，则不用再分图，即此选项会尽量保持手工分图效果。

## 图纸配置 Sheet Layout

图纸配置用来设置图纸大小、投影方向、管线宽度等，提供以下选项：

```json
    "SheetLayout": {
        "DwgSize": {
            "Index": 2,
            "Height": 420.0,
            "Width": 594.0
        },
        "Margin": {
            "Left": 5.0,
            "Bottom": 5.0,
            "Right": 5.0,
            "Top": 5.0
        },
        "ReservedArea": {
            "DrawingHeight": 30.0,
            "MaterialHeight": 30.0
        },
        "LineThickness": 0.3,
        "NorthDirection": 0,
        "FlowArrow": {
            "Component": 0,
            "Pipeline": 8
        }
    }
```

图纸尺寸及边距示意图如下所示：

<center>
    <img src="images/drawing_margins.png" /> <br> 图纸尺寸和边距
</center>

### 图纸尺寸 DwgSize

图纸尺寸可以通过设置索引或指定图纸宽度和高度。当是标准图纸时，可以通过索引来设置：

| Index | Drawing Size |
| ------|------------- |
| 0     | A2 (420x594) |
| 1     | A1 (594x841) |
| 2     | A2 (420x594) |
| 3     | A3 (297x420) |
| 4     | A4 (210x297) |

### DwgSize Height

当Height值大于0时，设置非标图纸的高度。

### DwgSize Width

当Width值大于0时，设置非标图纸的宽度。

### Margin Left

设置出图区域的左边距。

### Margin Right

设置出图区域的右边距。

### Margin Top

设置出图区域的上边距。

### Margin Bottom

设置出图区域的下边距。

### 管线宽度 LineThickness

设置管线宽度，取值范围为0~1.0。

<center>
    <img src="images/pipeline_width_01.PNG" /> <br> Pipeline Width = 1.0
    <img src="images/pipeline_width_02.PNG" /> <br> Pipeline Width = 0.2
</center>

### 投影方向 North Direction

设置ISO图的投影方向，即建北方向。建北方向有四个，如下所示：

Option | Description
------ | -----------
0      | 建北指向左上方向.
1      | 建北指向右下方向.
2      | 建北指向右上方向.
3      | 建北指向左上方向.
4      | 建北指向左下方向.

<center>
    <img src="images/IsoAlgo-1.0-002.png" /> <br> NorthDirection = 0
    <img src="images/IsoAlgo-1.0-003.png" /> <br> NorthDirection = 2
</center>

如果用户图框模板文件中已经有了建北符号，系统默认的建北箭头也可以关闭。详细配置可参考 [自定义文字](#user-defined-texts)。

### Flow Arrow - Component

设置是否标注在线仪表、阀门的流向箭头。

Option | Description
------ | -----------
0      | 标注在线仪表、阀门等部件的流向箭头。
1      | 不标注在线仪表、阀门等部件的流向箭头。

<center>
    <img src="images/flow_arrow_component_0.png" /> <br> Flow arrow component = 0
    <img src="images/flow_arrow_component_1.png" /> <br> Flow arrow component = 1
</center>

### Flow Arrow - Pipeline

设置是否标注管道流向箭头。

Option | Description
------ | -----------
0      | 标注管道流向箭头。
1      | 不标准管道流向箭头。

<center><img src="images/flow_arrow_pipeline.png" /> <br> 管道流向箭头 </center>

### 等级分界 Spec Break

控制管道等级分界Specification Breaks(Specification Changes)显示方式，有两种选项可以设置：

Option | Description
------ | -----------
0      | 默认设置，将管道等级显示在一个方框中
1      | 将管道等级分开显示在两个方框中

<center><img src="images/spec_break_0.png" /> <br> SpecBreak = 0</center>

<center><img src="images/spec_break_1.png" /> <br> SpecBreak = 1</center>

## 尺寸标注 Dimensioning

IsoAlgo管件尺寸标注分三层，中间层为Component，用来标注管件尺寸，主要有连续标注String和组合标注Composite。内层为支架Support标注，外层为总尺寸Overall标注。

```json
    "Dimensioning": {
        "Component": {
            "Type": 0,
            "Standouts": 11.0
        },
        "Overall": {
            "Type": 0,
            "Standouts": 16.0
        },
        "Support": {
            "Type": 0,
            "Standouts": 6.0
        }, 
        "FallIndicator": {
            "Type": 2, 
            "Limit": 5, 
            "Accuracy": 2
        },
        "SkewDepiction": {
            "SkewDisplay": 1, 
            "SkewFall": 0, 
            "Hatching": {
                "Type": 2, 
                "Spacing": 1.0, 
                "Extend": 20
            }
        }
    }
```

其中默认的各层标注距离Standouts如下图所示：

+ Support dimensions 6mm;
+ Component dimensions 11mm;
+ Overall dimesions 16;

<center><img src="images/dimension_standouts.png" /> <br> Dimensioning line standout distances </center>

### 管件尺寸标注 Commponent Dimension

管件尺寸标注有多种类型：

| Type | 说明  |
|----|------|
| 0  | 默认值，基本尺寸标注 |
| 4  | 每个管件尺寸都会进行标注 |
| 5  | 关闭管件尺寸标注 |

### 总尺寸标注 Overall Dimension

标注管线每个分支上的总尺寸。当Type设置为0时，则为关闭总尺寸标注。为1时，打开总尺寸标注。

| Type | 说明  |
|----|------|
| 0  | 关闭总尺寸标注 |
| 1  | 打开总尺寸标注 |

<center>
    <img src="images/dim_overall.png" /> <br> 总尺寸标注
</center>

### 支架尺寸标注 Support Dimensions

支吊架尺寸标注与管件连续尺寸标注在同侧，也可以设置到相反的方向。支吊架尺寸标注距离管线默认为6mm。

| Type | 说明  |
|----|------|
| 0  | 打开支架尺寸标注 |
| 1  | 关闭支架尺寸标注 |

### Reference Dimensions

IsoAlgo可以对引用尺寸进行标注，引用尺寸标注可以用来确定管线与结构，轴网、设备等的相对距离来辅助管线定位。

引用尺寸标注在PCF文件中的数据示例:

``` pcf
REFERENCE-DIMENSION
    REFERENCE-POINT-LOCATION
    CO-ORDS    14110.000    15900.000    13565.500        
    REFERENCE-DIMENSION-PRIME
    CO-ORDS    17000.000    15900.000    13565.500        
    REFERENCED-ITEM
    CO-ORDS    17000.000    -1000.000    13565.500        
    CO-ORDS    17000.000    79500.000    13565.500        
    SKEY    GRD
    MESSAGE
    TEXT    EW17m
REFERENCE-DIMENSION
    REFERENCE-POINT-LOCATION
    CO-ORDS    14110.000    15900.000    13565.500        
    REFERENCE-DIMENSION-PRIME
    CO-ORDS    14110.000    17500.000    13565.500        
    REFERENCED-ITEM
    CO-ORDS    27000.000    17500.000    13565.500        
    CO-ORDS    -5000.000    17500.000    13565.500        
    SKEY    GRD
    MESSAGE
    TEXT    SN17.5m
```

管道ISO图中的引用尺寸示例：

<center><img src="images/dimension_reference_1.png" /> <br> Reference Dimension </center>

### FallIndicator

对于只有Z方向上的坡度管，可以通过设置 `FallIndicator` 进行标示。 

坡度类型 `Type` 值可以设置如下：

| 值 | 说明  |
|----|------|
| 0  | 默认值，坡度显示为角度，如 FALL 1.5 |
| 1  | 坡度显示为坡比，如 FALL 1:20 |
| 2  | 坡度显示为百分比，如 FALL 5% |

<center><img src="images/fall_angle.png" /> <br> 0 坡度显示为角度 </center>

<center><img src="images/fall_ratio.png" /> <br> 1 坡度显示为坡比 </center>

<center><img src="images/fall_percentage.png" /> <br> 2 坡度显示为百分比 </center>

坡度范围限制 `Limit`

当管段在Z方向有坡度时，设置需要标注的坡度范围，在范围之内的会进行坡度标注，超出范围的不标注。

+ 当坡度类型为角度时，若要标注5度以内的坡度，则将此值设置为5；
+ 当坡度类型为坡比时，若要标注1:20以内的坡度，则将此值设置为20；
+ 当坡度类型为百分比时，若要标注0.30%的坡度，则将此值设置为0.3；

坡度精度设置 `Accuracy`

坡度精度设置用来设置需要对坡度值保留几位小数。

### Skew Fall

| SkewFall | Description |
|-------------|-------------|
| 0           | Default for 3d box depiction |
| 1           | 2D skew + fall indicator |

### Hatching

当斜管用三角来标注时，可以设置三角区域的填充方式：全填充、部分填充或不填充。

| Type | Description |
|------|-------------|
| 0    | 不填充   |
| 1    | 部分填充 |
| 2    | 全部填充 |

<center><img src="images/skew_hatch.png" /> <br> Skew hatch </center>

通过设置 *Hatching->Spacing* 来指定填充间隔。

## 图面标注 Annotation

设置管道ISO图面区域的选项，相关配置选项如下所示：

```json
    "Annotation": {
        "TextSize": 2.0,
        "SupportName": 1 
    }
```

### Text Size

设置管道ISO图出图区域中的文字大小，如尺寸标注文字，坐标标注文字，件号文字等。

<center><img src="images/anno_size.png" /> <br> 设置图面文字大小 </center>

### Support Name

设置支架在管道ISO图面上的信息输出，如除了支架材料编号以外，还可以标注支架名称和附加信息。其中支架名称数据来自于PCF文件中支架的 *NAME* 部分，附加信息来自于支架中的 *TEXT* 部分。支架名称标注选项如下所示：

| Value | Description |
|-------|-------------|
| 0     | ISO图面上不标注支架名称，只标支架编号 |
| 1     | ISO图面上标注支架名称和支架编号 |
| 3     | 只标支架名称，不标编号 |
| 5     | 不标编号，不标支架名称 |

PCF文件中的支架信息示例:

```pcf
SUPPORT
    CO-ORDS    234300.000    212785.000    105969.137     8
    SUPPORT-DIRECTION    NORTH
    SKEY    01HG
    ITEM-CODE    SEI_J920_A
    ITEM-DESCRIPTION    J920-A-8-1-A
    SUPPORT-TYPE    Pipe Support
    COMPONENT-ATTRIBUTE91    SUPP
    COMPONENT-ATTRIBUTE90    J920-A-8-1-A
    COMPONENT-ATTRIBUTE81    {00022303-0000-0000-C148-5D0E62648C07}
    COMPONENT-ATTRIBUTE82    1015
    COMPONENT-ATTRIBUTE98    1015-MS-16007
    WEIGHT    0.000
    UCI    {00022303-0000-0000-C148-5D0E62648C07}
    NAME    RS
    MESSAGE
    TEXT    J920-A-8-1-A
```

设置不同的值支架名称标注情况，当要标注支架名称时，将选项值设置为1，如下图左图所示，当不标注支架名称时，将选项值设置为0，如下图右图所示：

<center><img src="images/support_name.png" /> <br> 标注支架名称 </center>

## 材料列表 Material List

材料列表配置选项可以用来设置材料表在ISO图上的位置，材料表中文字大小，及材料表列的自定义等。相关配置选项如下所示：

```json
    "MaterialList": {
        "PlotList": 2,
        "TextSize": 2.0,
        "LineSpacing": 1.5,
        "Overflow":1,
        "ListStyle": 2, 
        "PipeLengthUnit": 1, 
        "DetailText": {
            "Description": 1,
            "DetailText": 0,
            "MaterialText": 0
        },
        "ItemCode": {
            "Length": 30,
            "Delimiter": 1
        },
        "BoltLength": {
            "Description": true, 
            "Itemcode": false
        }, 
		"ListFile": {
            "Output": true
        }
    },
    "MaterialColumn": {
        "Gridline": true,
        "Columns": [
            {
                "Title": "PT",
                "SubTitle": "NO",
                "Fill": "PARTNUM",
                "Width": 10.0
            },
            {
                "Title": "COMPONENT DESCRIPTION",
                "SubTitle": "",
                "Fill": "DESCRIPTION",
                "Width": 55.0
            },
            {
                "Title": "N.S.",
                "SubTitle": "(INS)",
                "Fill": "BORE",
                "Width": 14.6
            },

            {
                "Title": "ITEM CODE",
                "SubTitle": "",
                "Fill": "ITEMCODE",
                "Width": 35
            },
            {
                "Title": "QTY",
                "SubTitle": "",
                "Fill": "QUANTITY",
                "Width": 5
            }
        ]
    }
```

### Plot List

设置材料表在ISO图上的位置：

| Type | Description |
|------|-------------|
| 0    | 关闭材料表 |
| 1    | 材料表输出到左侧 |
| 2    | 材料表输出到右侧 |

<center>
    <img src="images/IsoAlgo-1.0-004.png" /> <br> Plot Material List Left
    <img src="images/IsoAlgo-1.0-005.png" /> <br> Plot Material List Right
</center>

### Text Size

设置材料表中的文字大小。

### Line Spacing

设置材料表中相邻两行文字之间的间隔距离。

### Overflow

Controls how a material list overflow situation is handled and how many overflow drawing is to be identified.

+ 0: Default to give automatic overflow onto a second Material List plotted alongside the first.
+ 1: Gives a second Dummy isometric containing the Overflow Material List but no pipeline graphics.

### 材料表样式 ListStyle

| ListStyle | Description |
|------|-------------|
| 0    | 默认材料表样式，会显示每个子类分组信息 |
| 1    | 材料表样式，会显示每个子类分组信息 |
| 2    | 材料表样式，不显示每个子类分组信息 |

<center>
    <img src="images/list_style_1.png" /> <br> 材料表样式 0/1
    <img src="images/list_style_2.png" /> <br> 材料表样式 2
</center>

### Detail Text

TODO.

### Item Code

ItemCode.Length 设置材料编码在材料表中显示的长度，默认显示材料编码的8个字符。

ItemCode.Delimiter TODO.

### Bolt Length

设置材料表中螺栓长度信息：

+ `Description`: 设置是否将螺栓长度信息输出到材料描述中。设置成 `false` 表示不将螺栓长度输出到材料描述中。
+ `ItemCode`: 设置是否将螺栓长度信息输出到材料编码中。设置成 `false` 表示不将螺栓长度输出到材料编码中。

<center><img src="images/bolt_length.png" /> <br> Bolt length in Material List Description</center>

## Pipe Length Unit

`PipeLengthUnit`设置材料表中管子长度的单位。

| 值 | 说明 |
|----|-----|
| 0  | 管子长度默认单位毫米(mm) |
| 1  | 设置管子长度单位为米，保留一位小数(n.nM)，如：10.6M |
| 2  | 设置管子长度单位为米，保留三们小数(n.nnnM)，如：1.678M |

<center><img src="images/pipe_length_unit_0.png" /> <br> 设置为0时，单位为毫米</center>

<center><img src="images/pipe_length_unit_1.png" /> <br> 设置为1时，单位为米，保留一位小数</center>

<center><img src="images/pipe_length_unit_2.png" /> <br> 设置为2时，单位为米，保留三位小数</center>

### List File Output

设置是否生成材料报表数据文件。如果生成文件，会以PCF/IDF文件名相同，文件后缀名为 *.bom*。

### Material Column

材料表中每一列中的数据都可以通过 `MaterailColumn` 来配置，以满足个性需求。可以设置每列的标题，列宽及填充文字。填充文字有以下系统内置字段：

| Fill | Description |
|------|-------------|
| PARTNUM | 部件编号 |
| DESCRIPTION | 部件材料描述 |
| BORE | 部件公称直径 |
| ITEMCODE | 部件材料编码 |
| QUANTITY | 部件数量 |

也要以设置填充为PCF中部件任意其它属性。

## 管段切割表 CuttingList

管道轴测图上的管段切割表（也叫下料表、切割清单），是管道预制/安装的核心加工依据，直接对应轴测图上的直管段，给出每段管子的规格、材质、长度、坡口、切割方式、编号等，用于工厂/现场精确下料、组对与追溯。把轴测图的空间尺寸转化为可直接切割的下料数据，避免现场量尺误差。与管段材料表、焊缝编号、预制工艺卡配套，实现预制—组对—焊接—安装全流程可追溯。

<center><img src="images/cut_list.png" /> <br> 管段切割表</center>

相关配置选项说明如下：

```json
    "CuttingList": {
        "Output": true, 
        "CutAllowance": {
            "OnShore": 50, 
            "OffShore": 30
        }, 
        "PieceList" : {
            "X": 520, 
            "Y": 200, 
            "Columns": [
                {
                "Title": "PIECE",
                "SubTitle": "NO",
                "Fill": "CUT-PIECE-NUMBER",
                "Width": 8.0
                },
                {
                "Title": "CUT",
                "SubTitle": "LENGTH",
                "Fill": "CUT-PIECE-LENGTH",
                "Width": 12.0
                },
                {
                "Title": "N.S",
                "SubTitle": "INS",
                "Fill": "BORE",
                "Width": 8.0
                },
                {
                "Title": "REMARKS",
                "SubTitle": "",
                "Fill": "CUT-PIECE-REMARKS",
                "Width": 8.0
                }
            ]
        }
    }, 
```

### Output 

控制是否在图面上输出管段切割表。`true`为输出管段切割表。

### 切割余量 Cut Allowance

对于焊接的管段，如果焊接类型为现场调整焊点Field Fit Weld(FFW)，则会根据配置选项增加切割余量。当管道连接设备、或者船舶分段合拢时，需要给连接设备的管段和合拢管段设置切割余量。当WELD的CATEGORY属于OFFSHORE时，使用`OffShore`中的切割余量，其它情况使用`OnShore`中设置的切割余量。

<center><img src="images/cut_allowance.png" /> <br> 管段切割余量 </center>

现场调整焊点标注会在焊点编号下方增加FFW标示，并在管段切割表中相应管段上增加相应的切割余量。

### 管段切割表位置

通过`PieceList.X`和`PieceList.Y`来设置管段切割表在图面上的坐标位置。

### 管段切割表列

通过`PieceList.Columns`来设置管段切割表每列数据。

| 字段       | 描述        |
|-----------|-------------|
| Title     | 列标题       |
| SubTitle  | 列副标题     |
| Fill      | 列填充内容   |
| Width     | 表格列宽     |

其中`CUT-PIECE-NUMBER`和`BORE`为系统内置字段，用于显示管段编号及管道公称直径，用户也可以使用`PIPE`中其它任意字段设置成列的内容。

如切割长度可以从`PCF`文件中的`PIPE`数据`CUT-PIECE-LENGTH`中获取：

<center><img src="images/cut_length.png" /> <br> 管段切割长度取值</center>

## 焊点配置 Weld Options

设置管道ISO图上的焊点信息，提供以下配置选项：

```json
    "WeldOptions": {
        "WeldNumber": true,
        "TextSize": 1.8, 
        "ShopStyle": 0, 
        "FieldStyle": 1, 
        "OffshoreStyle": 2, 
        "Output": true, 
        "WeldList": {
            "X": 460, 
            "Y": 200, 
            "Columns": [
                {
                "Title": "WELD.",
                "SubTitle": "NO",
                "Fill": "WELD-NUM",
                "Width": 8.0
                },
                {
                "Title": "SHOP/",
                "SubTitle": "FIELD",
                "Fill": "WELD-CATE",
                "Width": 8.0
                },
                {
                "Title": "WELD",
                "SubTitle": "SIZE",
                "Fill": "WELD-SIZE",
                "Width": 8.0
                },
                {
                "Title": "WELD",
                "SubTitle": "TYPE",
                "Fill": "WELD-TYPE",
                "Width": 8.0
                },
                {
                "Title": "WELD",
                "SubTitle": "LOCATION",
                "Fill": "WELD-LOCATION",
                "Width": 8.0
                }
            ]
        }
    }
```

### 焊点编号 WeldNumber

是否在管道ISO图上标注焊点编号，焊点编号信息取自PCF文件中WELD的**REPEAT-WELD-IDENTIFIER**属性值。焊点编号用圆圈标注。

以下为PCF文件中的焊点信息：

```pcf
WELD
    COMPONENT-IDENTIFIER    208
    MASTER-COMPONENT-IDENTIFIER    207
    END-POINT    191300.000    68440.000    9308.000    80    BW
    END-POINT    191300.000    68440.000    9308.000    80    BW
    SKEY    WW
    REPEAT-WELD-IDENTIFIER    62
    UCI    {8a9f5f368292b94b22bba11a0ea38692}
```

<center><img src="images/weld_number.png" /> <br> 标注焊点编号 </center>

### 焊点编号文字尺寸 TextSize

设置焊点编号文字大小。

### 车间焊点样式 ShopStyle

焊点根据作业环境不同，分为以下几种类型，通过焊点的SKEY来区分：

<center><img src="images/weld_skey.png" /> <br> 焊点类型 </center>

通过设置`ShopStyle`可以设置车间焊点编号的边框。

| ShopStyle | Description |
|-----------|-------------|
| 0         | 圆形边框     |
| 1         | 尖角边框     |
| 2         | 圆角边框     |
| 3         | 三角边框     |
| 4         | 钻石形边框   |
| 5         | 矩形边框     |
| 9         | 椭圆边框     |

### 现场焊点样式 FieldStyle

通过设置`FieldStyle`可以设置现场焊点编号的边框。

| FieldStyle | Description |
|-----------|-------------|
| 0         | 圆形边框     |
| 1         | 尖角边框     |
| 2         | 圆角边框     |
| 3         | 三角边框     |
| 4         | 钻石形边框   |
| 5         | 矩形边框     |
| 9         | 椭圆边框     |

<center><img src="images/weld_type.png" /> <br> 现场焊点样式=1 </center>

### 海上焊点样式 OffshoreStyle

通过设置`OffshoreStyle`可以设置海上焊点编号的边框。

| OffshoreStyle | Description |
|-----------|-------------|
| 0         | 圆形边框     |
| 1         | 尖角边框     |
| 2         | 圆角边框     |
| 3         | 三角边框     |
| 4         | 钻石形边框   |
| 5         | 矩形边框     |
| 9         | 椭圆边框     |

### 焊点报表 Weld List

焊点报表定义每列信息，其中`Fill`可以是`WELD`中其他任意属性字段，`Fill`中有一些系统内置字段，说明如下：

| Fill | Description |
|------|-------------|
| WELD-NUM  | 焊点编号字段 |
| WELD-CATE | 焊点类别，Shop/Field/Offshore |
| WELD-SIZE | 焊点尺寸     |
| WELD-TYPE | 焊点形式，对应WELD中的端部连接形式  |
| WELD-LOCATION | 焊点位置   |

通过`X`和`Y`设置焊点表在图面上的位置，生成的焊点列表如下所示：

<center><img src="images/weld_list.png" /> <br> 焊点报表 </center>

### Output Weld Report

是否将焊点编号信息输出到 *.csv* 文件。主要包含焊点编号、焊点类型以及焊点在图纸上的坐标位置信息。

<center><img src="images/weld_report.png" /> <br> 焊点报表文件 </center>


## Spool配置 SpoolOptions

IsoAlgo提供Spool的相关配置选项：

```json
    "SpoolOptions": {
        "Output": true, 
        "SpoolList" : {
            "X": 520, 
            "Y": 100, 
            "Columns": [
                {
                "Title": "PIPE SPOOLS",
                "SubTitle": "",
                "Fill": "TEXT",
                "Width": 8.0
                }
            ]
        }
    }, 
```

根据PCF文档规范要求，Spool在PCF文件中按如下格式处理：

```
SPOOL-IDENTIFIER
    CO-ORDS    9103822.544    7674729.396    2644.450
    TEXT SP1
```

其中坐标为管段上任意一点或管件端点，TEXT为图面上标注的文字。如果想在Spool列表中输出相关属性，可以在后面增加相应属性即可。

<center><img src="images/spool.png" /> <br> 标注Spool编号 </center>

## 图框文字 FrameTexts

当用户需要将管道设计温度、压力、管道等级等信息生成的ISO图中时，需要设置图框文字选项。通过指定图框文字的内容、位置、大小等，将相关文字输出到相应位置上。文字内容可以是管道、图纸等任意的属性数据。

图框文字配置数据如下所示：

```json
    "FrameTexts": {
        "PipeAttributes": [
            {
                "Name": "PIPING-NAME",
                "X": 480,
                "Y": 16,
                "Height": 3.0,
                "Width": 0.7,
                "Angle": 0
            },
            {
                "Name": "PIPING-SPEC",
                "X": 105,
                "Y": 20,
                "Height": 12.0,
                "Width": 0.7,
                "Angle": 0
            }
        ],
        
        "DrawingAttributes": [
        ],
        
        "UserDefinedTexts": [
            {
                "Name": "ISO DWG",
                "X": 535,
                "Y": 16,
                "Height": 5.0,
                "Angle": 0
            },
            {
                "Name": "A2",
                "X": 580,
                "Y": 26,
                "Height": 3.5,
                "Angle": 0
            },
            {
                "Name": "SHEET-INDEX",
                "X": 535,
                "Y": 8,
                "Height": 3.5,
                "Angle": 0
            },
            {
                "Name": "SHEET-SIZE",
                "X": 550,
                "Y": 8,
                "Height": 3.5,
                "Angle": 0
            },
            {
                "Name": "NORTH-ARROW",
                "X": 50,
                "Y": 480,
                "Height": 3.5,
                "Angle": 0
            }
        ]
    }
```

### Pipe Attributes

设置管道属性文字，管道属性文字内容包括管道名称、管道等级、设计温度、压力等。管道属性文字数据来源于PCF文件中的 **PIPELINE-REFERENCE** 中的内容，如下所示：

```pcf
PIPELINE-REFERENCE   1015-MS-10001
    PIPING-SPEC   B22A
    INSULATION-SPEC   HC=100 mm
    PAINTING-SPEC   UNDEFINED
    TRACING-SPEC   HC
    ATTRIBUTE191   1015-MS-10001-16"-B22A-300-HC-R4
    ATTRIBUTE9   2023-05-15 22:33:06
    ATTRIBUTE186   R4
    ATTRIBUTE195   100
    ATTRIBUTE193   MP Steam
    ATTRIBUTE192   {00033457-0000-0000-2600-5D0E62648C07}
    HIGHEST-WELD-NUMBER    1    1024
    ITEM-ATTRIBUTE0    MATERIAL-USER0
    ITEM-ATTRIBUTE0    MATERIAL-USER0
```

> 其中 **PIPING-NAME** 是系统内置字段，用来设置管线名称。

通过 *X, Y* 来设置文字位置。

通过 *Height* 来设置文字大小。当不想显示文字时，可以将 *Height* 设置为0。

### Drawing Attributes

TODO.


### User Defined Texts 

用户自定义文字即任意文字，这些文字直接输出到图面相应的位置上。文字内容设置在 *Name* 中。系统内置几个特殊文字，用于控制建北箭头和图纸页码，如下所示：

```json
        "UserDefinedTexts": [
            {
                "Name": "ISO DWG",
                "X": 535,
                "Y": 16,
                "Height": 5.0,
                "Angle": 0
            },
            {
                "Name": "A2",
                "X": 580,
                "Y": 26,
                "Height": 3.5,
                "Angle": 0
            },
            {
                "Name": "SHEET-INDEX",
                "X": 535,
                "Y": 8,
                "Height": 3.5,
                "Angle": 0
            },
            {
                "Name": "SHEET-SIZE",
                "X": 550,
                "Y": 8,
                "Height": 3.5,
                "Angle": 0
            },
            {
                "Name": "NORTH-ARROW",
                "X": 50,
                "Y": 480,
                "Height": 3.5,
                "Angle": 0
            }
        ]
```

其中：

 + `NORTH-ARROW`：用来控制建北箭头的位置及是否显示。`X`和`Y`用来控制系统默认建北符号的位置。当`Height`设置为0时，则关闭建北箭头符号。

 + `SHEET-INDEX`：用于输出当前图纸是第几页；

 + `SHEET-SIZE`：用于输出PCF生成的总的图纸页数。


## 替代文字 ATexts

替代文字（Alternative Texts， 缩写为AText）是IsoAlgo的一个强大功能，用来替代管道ISO图面上的文字。可以将ISO图面上的文字替换成需要的，如使用中文替代等。

每一个替代文字都有一个唯一编号，通过将指定编号的替代文字更换成自己所需要的文字。

TODO.


## 管道ISO图示例

以下是由IsoAlgo生成的管道ISO图示例:

<center>
    <img src="images/sample_iso_01.png" /> <br> 管道ISO图示例 1
    <img src="images/sample_iso_02.png" /> <br> 管道ISO图示例 2
    <img src="images/sample_iso_03.png" /> <br> 管道ISO图示例 3
    <img src="images/sample_iso_04.png" /> <br> 管道ISO图示例 4
    <img src="images/sample_iso_05.png" /> <br> 管道ISO图示例 5
</center>

## 联系我们

图核科技专注于工厂数字化软件开发，形成以下具有自主知识产权的产品：

+ 工厂数字化助手 PlantAssistant

+ 管道轴测图引擎 IsoAlgo

+ 三维智能出图软件 AutoDraft

+ 三维管道设计软件 PipeCAD

关于以上产品的任何问题，都可以通过邮件: <whtuhe@qq.com> 与我们取得联系。发送邮件时请注明以下内容：

+ 公司名称

+ 产品名称

+ 联系人

+ 联系电话

