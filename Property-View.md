A Property View is a HTML 5 web page and designed to be a configuration panel for a Widget.

# Interaction with Creator Central

## Registration

Developers must follow the [Registration Flow](Registration-Flow#property-view-registration) to establish the communication to Creator Central.

## Between your package and property view

Once the bidirectional communications are established successfully, a Property View page can use [sendToPackage](Send-Events-To-Creator-Central#send-to-package) to send messages to the Package.
The Package can also use [sendToPropertyView](Send-Events-To-Creator-Central#send-to-property-view) to communicate with the Property View.

## Persistent data

Creator Central can help you keep some important data such as user configurations or tokens.

When the Property View is displayed, a [didReceiveWidgetSettings](Receive-Events-from-Creator-Central#on-widget-settings-arrived) event will be given.
The Property View can use this information to display its settings in its web page.

You can use [setWidgetSettings](Send-Events-To-Creator-Central#set-widget-settings) to save settings for the widget's instance persistently.
The package will also automatically receive a [didReceiveWidgetSettings](Receive-Events-from-Creator-Central#on-widget-settings-arrived) event with the new settings.

You can also use [setPackageSettings](Send-Events-To-Creator-Central#set-package-settings) to save some data globally for the package (third-party access key, user settings, etc.).
But we recommend you to only use this in your Package.

# Elements

We recommend using our integrated CSS which includes all supported HTML elements style.
Here are some commonly used components. 
- [Input Field](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample#input-field)
- [Combobox](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample#combobox)
- [Radio](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample#radio)
- [Checkbox](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample#checkbox)
- [Textarea](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample#textarea)
- [Integrated elements](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample#integrated-elements)

You can find demo codes in our [PropertyViewSample](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample) project.

# Sample

You can download the [PropertyViewSample](https://github.com/AVerMedia-Technologies-Inc/PropertyViewSample) for your development.
Please consider to apply the CSS we provided. This make the Property View more consistent to our users.

# Debugging

The Qt WebEngine module provides web developer tools that make it easy to inspect and debug layout and performance issues of any web content.
For more detail, reference to [Qt WebEngine Debugging and Profiling](https://doc.qt.io/qt-6/qtwebengine-debugging.html).

Yo can use Google Chrome's web developer tools to debug your property view pages.

To enable the HTML remote debugger in Creator Central.

### Creator Central for Windows

- Close and leave Creator Central
- Open Registry Editor
- Find `HKEY_CURRENT_USER\SOFTWARE\AVerMedia\CreatorCentral`
- Add a DWORD (32-bit) value named `ax_html_remote_enabled` and set hex value to 1.
- Start Creator Central
- Open your Google Chrome browser and navigate to **localhost:42789**

### Creator Central for macOS

- Close and leave Creator Central
- Use the following command in the Terminal.
```
defaults write com.avermedia.AVerMedia-Creator-Central ax_html_remote_enabled -bool YES
```
- Start Creator Central
- Open your Google Chrome browser and navigate to **localhost:42789**

### Creator Central Simulator

Follow above instructions on your platform. DevTools is enabled by default.
You can open your Google Chrome and navigate to **localhost:42788**
