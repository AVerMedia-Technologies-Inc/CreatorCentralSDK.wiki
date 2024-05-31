A Display View is a Widget's front end view to users.

# Introduction

The display view is a view created by Creator Central for a widget. 
A default state is required in [PackageConfig.json](Package-Configuration#widget-states).

In the [widget list](Terminology#widget-list), you can see a widget is shown with its icon and title.
When user drag a new widget to the [Panel](Terminology#panel), Creator Central will load the default state of the widget.

# States

A widget can have multiple [states](Package-Configuration#widget-states).
You can directly provide two icon resource files and use [changeState](Send-Events-To-Creator-Central#change-widget-state) to switch between them.

For example, a switch widget can have an __ON__ state and an __OFF__ state.

# Layouts

A widget can have multiple [layouts](Package-Configuration#widget-layouts). 
You may design a widget with different aspect ratios or use multiple grids.
Creator Central will help user to choose any of them.

For example, the Spotify Play Info widget have a large 3 * 2 layout, a medium 2 * 2 layout and a 3 * 1 layout.
![spotify multi-layout](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/spotify_info_multi_layout1.png)

The table shows how many pixels are used per width and height.

| Grid | Width | Height |
|:----:|:-----:|:------:|
|  1   |  150  |  108   |
|  2   |  308  |  224   |
|  3   |  466  |  340   |
|  4   |  624  |  456   |
|  5   |  782  |  ---   |

# Layers

There are 4 layers in widget display view: action effect, image, state title and state image.

![widget display view](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/widget-display-view.png)

## Action effect

There are 3 effects provided by Creator Central: **press**, **invalid** and **clear**.

![widget action effects](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main//v2/images/widget-action-effect.png)

All widgets will be loaded with clear effect.
You can use [changeActionEffect](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/wiki/Send-Events-To-Creator-Central#change-widget-action-effect) to change effects.

* Note: Invalid state only supports 1x1 widget now.

## Image

It is an overlay image. It will cover all state titles and state images and have custom display by yourself.
You can use [changeImage](Send-Events-To-Creator-Central#change-widget-image) to set what you need.

Please note that the overlay image is not stored persistently and will be lost when app is unloaded.

## State Title

A state title is a small text attached with your widget.

There are a few ways to change the state image:
- A user change it (if available). It will be stored persistently.
- Use [changeTitle](Send-Events-To-Creator-Central#change-widget-title) to change it. It will be lost when app is reloaded.
- A state change. Use [changeState](Send-Events-To-Creator-Central#change-widget-state) to change it.

## State Image

A state image is a icon file that is shown at the bottom of the display view.

There are a few ways to change the state image:
- A user change it (if available). It will be stored persistently.
- Use [changeIcon](Send-Events-To-Creator-Central#change-widget-icon) to change it. It will be lost when app is reloaded.
- A state change. Use [changeState](Send-Events-To-Creator-Central#change-widget-state) to change it. 

# Debugging

For debugging, you can use the [Simulator](Simulator) to test your widget. 
Simulator can help you to test your widget in a controlled environment.
It also can capture the stdout and stderr from your binary or javascript console log.

If you are using JavaScript, you can also use the browser's developer tools to debug your widget.
See [Property View Debugging](Property-View#debugging) for more information.
