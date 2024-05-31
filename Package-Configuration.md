Here is an example of [PackageConfig.json](https://github.com/AVerMedia-Technologies-Inc/NumberToolbox/blob/main/Source/PackageConfig.json) file from our [NumberToolbox](https://github.com/AVerMedia-Technologies-Inc/NumberToolbox) sample. You can find more sample projects in our [Samples](Samples)

Developers should modify the fields for your Package/Widget.

``` json 
{
    "Author": "AVerMedia",
    "Description": "This kit contains counter and random number generator toolbox",
    "Name": "Number Toolbox",
    "UUID": "com.avermedia.package.number.toolbox",
    "Icon": "images/mainpage_btn_tool_counter.svg",
    "URL": "https://www.avermedia.com/gaming/creatorcentral",
    "Version": "1.0.0",
    "Runtime": {
        "mac": {
            "type": "bin",
            "target": "Template.app",
            "MinimumVersion": "11.0"
        },
        "win": {
            "type": "bin",
            "target": "Template.exe",
            "MinimumVersion": "10.0"
        }
    },
    "CreatorCentral": {
        "MinimumVersion": "1.1",
        "SDKVersion": 2
    },
    "Widgets": [
        {
            "Name": "Counter",
            "Icon": "images/mainpage_btn_tool_counter.svg",
            "Tooltip": "Counter",
            "UUID": "com.avermedia.widget.counter",
            "PropertyViewPath": "property/counter/index.html",
            "MultiActionSupported": false,
            "States": [
                {
                    "Image": "images/mainpage_btn_tool_counter.svg",
                    "Title": "Counter"
                }
            ],
            "Layouts": [
                {
                    "Title": "Counter",
                    "Icon": "images/mainpage_btn_tool_counter.svg",
                    "Width": 1,
                    "Height": 1
                }
            ]
        },
        {
            "Name": "Random",
            "Icon": "images/mainpage_btn_tool_random_number.svg",
            "Tooltip": "Random",
            "UUID": "com.avermedia.widget.random.generator",
            "PropertyViewPath": "property/random/index.html",
            "MultiActionSupported": false,
            "States": [
                {
                    "Image": "images/mainpage_btn_tool_random_number_bg.svg",
                    "Title": "Random"
                }
            ],
            "TitleEditable": false,
            "TitleViewEditable": false,
            "IconEditable": false
        }
    ]
}
```

# Members

| Members        | Type     | Description                                                                                                                                                                                                                         |
|----------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Author         | Required | The author of the Package. This string will be displayed to the user in Creator Central Widget Store.                                                                                                                               |
| Description    | Required | Provides a general description of what the package does. This string will be displayed to the user in Creator Central Widget Store.                                                                                                 |
| Name           | Required | The name of the Package. This string will be displayed to the user in the Widget List and Creator Central Widget Store both.                                                                                                        |
| UUID           | Required | This is a unique identifier used to identify the package. See [Package Unique Identifier](Architecture.md#package-unique-identifier).                                                                                               |
| Icon           | Required | The relative path to a PNG image. This image will be displayed to the user in the Widget List and Creator Central Widget Store both. The Recommended image size is 75 x 54 in pixel. Creator Central supports PNG, SVG and GIF now. |
| URL            | Optional | A site to provide more information about the package.                                                                                                                                                                               |
| Version        | Required | Package's semantic version (1.0.0).                                                                                                                                                                                                 |
| Runtime        | Required | Package executable file and platform information. See [Runtime](#runtime).                                                                                                                                                          |
| CreatorCentral | Required | Minimal supported Creator Central App version and SDK version of this Package. See [CreatorCentral](#creatorcentral).                                                                                                               |
| Widgets        | Required | An array of widgets in this Package. One Package can have one or multiple widgets. See [Widgets](#widgets).                                                                                                                         |


## Runtime

The relative path to the HTML/binary file containing the package code.

| Member | Type     | Description      |
|--------|----------|------------------|
| mac    | Required | macOS platform   |
| win    | Required | Windows platform |

Each platform needs to specify its executable files and platform requirements.
A web application will be loaded into an internal Chromium-based browser instance and a binary application will be started in the background.

| Member         | Type     | Description                                                            |
|----------------|----------|------------------------------------------------------------------------|
| Type           | Required | The type of the package executable. <ul><li>web</li><li>bin</li></ul>  |
| Target         | Required | The relative path to the HTML/binary file containing the package code. |
| MinimumVersion | Required | The minimum version of platform.                                       |


## CreatorCentral

Package can list its minimal supported version of Creator Central App version and SDK version.

| Member         | Type     | Description                             |
|----------------|----------|-----------------------------------------|
| MinimumVersion | Required | The minimum version of Creator Central. |
| SDKVersion     | Required | The current SDK version is 2.           |


## Widgets

One Package can have one or multiple widgets. For example, our [NumberToolbox](https://github.com/AVerMedia-Technologies-Inc/NumberToolbox) sample has 2 widgets: *Count* and *Random*.

| Member               | Type     | Description                                                                                                                                                                                |
|----------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name                 | Required | The name of the widget. This string will be displayed to the user in the Widget List.                                                                                                      |
| Icon                 | Required | Widget icon resource file path. This icon will be displayed to the user in the Widget List. The Recommended image size is 75 x 54 in pixel. Creator Central supports PNG, SVG and GIF now. |
| Tooltip              | Optional | The string is displayed as a tooltip when the user leaves the mouse over your widget in the Widget List.                                                                                   |
| UUID                 | Required | The unique identifier of the widget. See [Package Unique Identifier](Architecture.md#package-unique-identifier) as well.                                                                   |
| PropertyViewPath     | Optional | The relative path to the Property View HTML file. If missing, the widget will have no Property View.                                                                                       |
| TitleEditable        | Optional | Indicates if the Widget title can be changed by user. False is read-only. Default value is true.                                                                                           |
| TitleViewEditable    | Optional | Indicates if the Widget title style can be changed by user. False is read-only. Default value is true.                                                                                     |
| IconEditable         | Optional | Indicates if the Widget icon can be changed by user. False is read-only. Default value is true.                                                                                            |
| MultiActionSupported | Optional | Indicates if the Widget supports multi-action. Default value is true. See [Multi-Action](Architecture#multi-action).                                                                       |
| States               | Required | Specifies an array of states. See [Widget States](#widget-states).                                                                                                                         |
| Layouts              | Optional | Specifies an array of layouts. See [Widget Layouts](#widget-layouts). If no layout information is provided, the widget will be treated as a 1 * 1 sized.                                   |


### Widget States

Each widget can have one or more states. For example, the Switch widget can have two states, ON and OFF.
The package can send a [changeState](Send-Events-To-Creator-Central#change-widget-state) event.

| Member | Type     | Description                                                                                                                     |
|--------|----------|---------------------------------------------------------------------------------------------------------------------------------|
| Image  | Required | The default image for the state. The Recommended image size is 75 x 54 in pixel. Creator Central supports PNG, SVG and GIF now. |
| Name   | Optional | The default name of the state.                                                                                                  |

Check [Display View/States](Display-View#states) for more information.


### Widget Layouts

Creator Central supports multiple layouts defined by widgets in the package to meet functional needs.
The unit of width and height is a grid on the panel. The total size of the panel is a 5 * 4 grid.
This means you can use sizes from 1 * 1 to 5 * 4 to design your widgets to meet specific functional needs.

| Members | Type     | Description                                                                             |
|---------|----------|-----------------------------------------------------------------------------------------|
| Title   | Required | The string will be shown on Widget List.                                                |
| Icon    | Required | The image will be shown on Widget List. The recommend image size is 120 * 120 in pixel. |
| Width   | Required | The width of display view in grid. Maximum is 5.                                        |
| Height  | Required | The height of display view in grid. Maximum is 4.                                       |

If no layout information is provided, the widget will be treated as a 1 * 1 sized.

Check [Display View/Layouts](Display-View#layouts) for more information.

# Localization

We understand that localization is a very important feature to all packages/widgets.
You can provide the localizations in JSON files located in `lang` folder. 
For example, you can include a `zh_tw.json` file to localize the package configuration in Tradition Chinese.
``` json
{
    "Name": "Number Toolbox",
    "Description": "This kit contains counter and random number generator toolbox",
    "com.avermedia.widget.counter": {
        "Name": "Counter",
        "Tooltip": "Counter",
        "States": [
            {
                "Title": "Counter"
            }
        ],
        "Layouts": [
            {
                "Title": "Counter"
            }
        ]
    },
    "com.avermedia.widget.random.generator": {
        "Name": "Random",
        "Tooltip": "Random",
        "States": [
            {
                "Title": "Random"
            }
        ],
        "Layouts": [
            {
                "Title": "Random"
            }
        ]
    }
}
```
These fields are similar to PackageConfig.json. All of them are optional. 
That means if you don't provide a localization string, we will use the string from the PackageConfig.json. 

Creator Central currently supports the following languages:
- English: en.json
- Traditional Chinese: zh_tw.json
- Simplified Chinese: zh_cn.json
- Japanese: ja.json
- Korean: ko.json
- German: de.json
- Spain: es.json

Check our sample project [IFTTT](https://github.com/AVerMedia-Technologies-Inc/IFTTT) for more information. 
