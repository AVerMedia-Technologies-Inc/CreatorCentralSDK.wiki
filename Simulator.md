![](https://img.shields.io/badge/Simulator-1.1.0-blue)
- Windows [Creator.Central.Simulator_v1.1.0.zip](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/releases/download/SDK_v2.0.5/Creator.Central.Simulator_v1.1.0.zip)
- macOS [CreatorCentralSimulator_v1.0.0.6.dmg.zip](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/releases/download/SDK_v2.0.5/CreatorCentralSimulator_v1.0.0.6.dmg.zip)

# Introduction

The simulator is a tool provided by Creator Central to help you develop and test your widgets before deploying them.
The simulator is a standalone application that can be run on Windows and macOS. The simulator will simulate the Creator Central application environment and allow you to test your widgets in a controlled environment.

# Installation

It requires no installation on Windows platform. Just download the zip file and extract it to a folder. Then run the executable file.

On macOS, download the dmg file and mount it. You can directly use it or drag the application to the Applications folder.

# Usage

## Simulator

The first time you run the simulator, you will see the main screen. The main screen is the same as the Creator Central application. You can import your widgets by selecting the **Import** button and selecting the widget package folder.
Our simulator can load an unpacked package folder. The package folder should contain the [PackageConfig.json](Package-Configuration) file and the widget folders.

![main](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/simulator_v1p1p0_main.png)

Once you have imported your widgets, all your widgets will be listed on the left side of the screen. You can click on them to load them into the main panel.

![main: load clock](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/simulator_v1p1p0_with_clock_loaded.png)

- You can choose to **Reload** the package to restart the package binary or the main javascript file.
- **Unload** is used to remove the package from the simulator. It is also used to simulate uninstalling the package from Creator Central.
- Once you load a widget, you can see the widget's display view in the main panel. You can interact with the widget by clicking the buttons in the left control pane. They are used to simulate the events sent from Creator Central to the widget.
- The log window will show the log messages from the widget. You can use it to debug your widget. Use **Log** button to show or hide the log window.
- A language selector is provided to simulate the language change event. You can use it to test your widget's localization feature.
- **Sleep** and **Wake Up** buttons are used to simulate the sleep and wake up events of your computer. Some widgets may have different behaviors in these two states.
- Use the **Export** button to export the package file. The exported package file can be imported into Creator Central for testing or deploying.

### Log Window

Our log windows show 3 different logs from various sources:
- App logs: The simulator will show some useful log messages from the simulator itself.
- Debug Messages: [sendLog](Send-Events-To-Creator-Central#send-log) will send messages to the log window.
- Process logs: stdout and stderr from the package binary or javascript console log will be shown here.

![log](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/simulator_v1p1p0_log.png)

## Validator

The validator is a tool to help you validate your package before deploying it to Creator Central.
It will check the package structure and the content of the package. 
It will also check the compatibility of the package with the simulator.
Check [PackageConfig.json](Package-Configuration) for more information about the package structure.

![log](https://github.com/AVerMedia-Technologies-Inc/CreatorCentralSDK/blob/main/v2/images/validator_empty.png)

## DevTools for JavaScript Widgets

The Qt WebEngine module provides web developer tools that make it easy to inspect and debug layout and performance issues of any web content.
For more detail, reference to [Qt WebEngine Debugging and Profiling](https://doc.qt.io/qt-6/qtwebengine-debugging.html).

By default, the Qt WebEngine debugging is enabled in Simulator. Open your browser and navigate to localhost:42788.
If you cannot start Qt DevTools on your computer, it may be caused by some other applications use port 42788.
Not much we can help. Sorry.
