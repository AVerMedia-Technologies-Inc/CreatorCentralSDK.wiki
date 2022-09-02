# Overview

Creator Central is a utility application that helps you manage your AX devices.
It loads all the custom packages when the application starts.

WebSocket APIs allow bidirectional communication between the packages and the Creator Central application using JSON.
![architecture](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/01_architecture.jpg)

## Package Registration

Creator Central will provide a specific WebSocket port to the Package.
A Package must follow the [Registration Flow](Registration-Flow) to establish the bidirectional communication between Creator Central and itself.


## Key Events

Only one instance of the Package will be executed by Creator Central.
When multiple widgets in the same package are running in Panel, the Package must handle all events by the identifier in them.
Those events include user [press down](Receive-Events-from-Creator-Central#action-down)/[press up](Receive-Events-from-Creator-Central#action-up), [widget triggered](Receive-Events-from-Creator-Central#action-triggered) on AX devices, etc.

## Cross Platform

Creator Central is an application that runs on Windows and macOS, So it supports cross-platform packages for Windows and macOS.
These packages can be executables written in JavaScript, C++ or other programming languages.

For widgets use executable format, we recommand you to consider to separate Windows and macOS into different packages. There are many studies that suggest people prefer smaller apps more than larger ones. So before you package and publish your app, try to remove anything not necessary from your package.

# Package
![package components](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/02_package_components.png)

A package is composed of 4 parts:

- PackageConfig.json: describes the package (name, author, icon, etc.) and defines the widgets
- Runtime: the runtime instance executed on startup. It controls the main business logic and updates the display content.
- Property View: user configurations to the widget (if necessary)
- Resources: images, etc.

The [PackageConfig.json](Package-Configuration) file has a Runtime member indicating the path to the plugin's executable instance.
Please read the document for more detail information.

An HTML file (in case you use JavaScript) or a compiled command-line tool (C++, Objective-C, C#, ...) to run in a separate process.

You can learn the [how to package your widgets for publication](Publish-Your-Package).


## Package Unique Identifier

Every Package must have a unique identifier in Creator Central.
The unique identifier must be contained only lowercase **alphanumeric characters**(a-z, 0-9), **hyphen**(-), and **period**(.).
We strongly suggest to name your identifier in **reverse-DNS** format.

For example, a **Hello World** package made by AVerMedia(avermedia.com).
We will use `com.avermedia.helloworld` as the unique identifier of this Hello World package.
This package has a **Morning** widget, and we can name it `com.avermedia.helloworld.morning`.


## Package Instance

Each package is a single instance in Creator Central. In other words, your app will be launched once and one time only.

When Creator Central launches your app, you can [receive events](Receive-Events-from-Creator-Central) in your app instance.
A package instance can also [send events](Send-Events-To-Creator-Central) to Creator Central. Make sure you read the documents.

Each widget instance has its [context](#context) and maintained by Creator Central.
Even you have only one widget in your package, a user may drag multiple instances to Creator Central Panel.
Remember each widget may have its own configurations so make sure you can handle them well.

You can also use [setPackageSettings](Send-Events-To-Creator-Central#set-package-settings) to save some data globally for the package (third-party access key, user settings, etc.).

# Widgets

A package can have one or multiple widgets in its [Package Configuration](Package-Configuration#widgets).
Developers must define these widgets correctly for Creator Central.
Please read the documents or check our [samples](Samples).

Each Widget must also have its own Unique Identifier for the Creator Central application to identify widgets in the same package.
We strongly suggest to name your identifier in **reverse-DNS** format.
You can follow the [same rule](#package-unique-identifier) for the Package.


## Context

Creator Central will give every widget a `context` and will use it to identify them.
Please note that it is different from its own identifier defined in [Package Configuration](Package-Configuration).

## States

A widget can have multiple [states](Package-Configuration#states). For example, a switch widget can have an ON state and an OFF state. You can directly provide two icon resource files and use [changeState](Send-Events-To-Creator-Central#change-widget-state) to switch between them.

## Layouts

A widget can have multiple [layouts](Package-Configuration#layouts). You may design a widget with different aspect ratios or use multiple grids. For example, a chat box widget may have a large 5 * 4 fullscreen layout and a smaller 2 * 2 size one. Creator Central will help user to choose any of them.

## Effects

There are 3 effects provided by Creator Central: **press**, **invalid** and **clear**.

![widget action effects](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main//v2/images/widget-action-effect.png)

All widgets will be loaded with clear effect. 
You can use [changeActionEffect](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/wiki/Send-Events-To-Creator-Central#change-widget-action-effect) to change effects.


# Property View

A Property View is a HTML5 webpage and designed to be a configuration panel for a Widget.
Creator Central will load your property view page in a Chromium-based browser container.

Check [Property View](Property-View) for more detail information.
