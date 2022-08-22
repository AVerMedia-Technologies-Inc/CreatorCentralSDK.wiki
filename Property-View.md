A Property View is a HTML5 webpage and designed to be a configuration panel for a Widget.
Creator Central will load your property view page in a Chromium-based browser container.

Developers must follow the [Registration Flow](Registration-Flow#property-view-registration) to establish the communication to Creator Central.
Once the bidirectional communications are established successfully, a Property View page can use [sendToPackage](Send-Events-To-Creator-Central#send-to-package) to send messages to the Package.
The Package can also use [sendToPropertyView](Send-Events-To-Creator-Central#send-to-property-view) to communicate with the Property View.

When the Property View is displayed, a [didReceiveWidgetSettings](Receive-Events-from-Creator-Central#on-widget-settings-arrived) event will be given.
The Property View can use this information to display its settings in its webpage.

You can use [setWidgetSettings](Send-Events-To-Creator-Central#set-widget-settings) to save settings for the widget's instance persistently.
The package will also automatically receive a [didReceiveWidgetSettings](Receive-Events-from-Creator-Central#on-widget-settings-arrived) event with the new settings.

You can also use [setPackageSettings](Send-Events-To-Creator-Central#set-package-settings) to save some data globally for the package (third-party access key, user settings, etc.).
But we recommend you to only use this in your Package.

You can download the Property View Template for your development here.
Please consider to apply the CSS we provided. This make the Property View more consistent to our users.