Once a plugin is loaded by the Creator Central app, and the user sets some keys to use the Widget, 
the Package will receive some events. Similarly, when a Property View is displayed, it will receive some events.

Both the Package and the Property View can receive these events:

| Event                                                     | Description                                                                                                                                                                   |
|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [didReceiveWidgetSettings](#on-widget-settings-arrived)   | When a widget is displayed or a widget setting is changed. You can also send a [getWidgetSettings](Send-Events-To-Creator-Central#get-widget-settings) to receive this event. |
| [didReceivePackageSettings](#on-package-settings-arrived) | When a [getPackageSettings](Send-Events-To-Creator-Central#get-package-settings) event is sent.                                                                               |

These events will be sent to Package only. 

| Event                                                     | Description                                                                                                                         |
|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| [actionDown](#action-down)                                | When a user pressed the widget on the panel or a function key of AX devices. It will also be triggered when a knob is pressed down. |
| [actionUp](#action-up)                                    | When a user released his finger from the panel or a function key of AX devices. It will also be triggered when a knob is released.  |
| [actionTriggered](#action-triggered)                      | When a user pressed and then released within a widget.                                                                              |
| [widgetWillAppear](#widget-appear)                        | When a widget instance is about to be displayed on Creator Central.                                                                 |
| [widgetWillDisappear](#widget-disappear)                  | When a widget instance is about to be removed from Creator Central.                                                                 |
| [propertyViewDidAppear](#property-view-appear)            | When the Property View is displayed in the Panel.                                                                                   |
| [propertyViewDidDisappear](#property-view-disappear)      | When the Property View is removed from the Panel.                                                                                   |
| [applicationWillTerminate](#application-terminate)        | When Creator Central is about to terminate.                                                                                         |
| [didReceiveWidgetTitle](#on-widget-title-arrived)         | When [getWidgetTitle](Send-Events-To-Creator-Central#get-widget-title) event is sent or a user changes the title.                   | 
| [didReceiveWidgetIcon](#on-widget-icon-arrived)           | When [getWidgetIcon](Send-Events-To-Creator-Central#get-widget-icon) event is sent or a user changes an icon.                       |
| [didReceiveFontAttribute](#on-widget-title-style-arrived) | When [getFontAttribute](Send-Events-To-Creator-Central#get-widget-title-style) event is sent or user changes the style.             |
| [sendToPackage](#on-package-message-arrived)              | When a message is sent via [sendToPackage](Send-Events-To-Creator-Central#send-to-package).                                         |

The Property View will receive these events. The Package won't receive them.

| Event                                               | Description                                                                                           |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [sendToPropertyView](#on-property-message-received) | When a message is sent via [setToPropertyView](Send-Events-To-Creator-Central#send-to-property-view). |


# Events can be received in Package and Property View

## On Widget Settings Arrived

This event will be sent to Package and Property View under the following scenario.
- A [getWidgetSettings](Send-Events-To-Creator-Central#get-widget-settings) event is sent to retrieve the persistent data stored for the widget.
- A Widget is loaded to be displayed in the Panel.
- A [setWidgetSettings](Send-Events-To-Creator-Central#set-widget-settings) event is sent to store a persistent copy for the widget.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "didReceiveWidgetSettings",
    "context": "<uniqueIdentifier>",
    "payload": { }
}
```

| Members | Description                                    |
|---------|------------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.       |
| event   | didReceiveWidgetSettings                       |
| context | A unique identifier of the widget's instance.  |
| payload | A JSON data contains persistently stored data. |

This API has been introduced in SDK 2.0.

## On Package Settings Arrived

A `didReceivePackageSettings` event will be received after sending the [getPackageSettings](Send-Events-To-Creator-Central#get-package-settings) event to retrieve the persistent data stored for the Package.

``` json
{
    "event": "didReceivePackageSettings",
    "payload": { }
}
```

| Members | Description                                    |
|---------|------------------------------------------------|
| event   | didReceivePackageSettings                      |
| payload | A JSON data contains persistently stored data. | 

This API has been introduced in SDK 2.0.

# Events can be received in Package only

## Action Down

When the user presses a display view on the panel or a function key of AX devices, the package will receive the `actionDown` event.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "actionDown",
    "context": "<uniqueIdentifier>",
    "payload": {
        "state": 0
    }
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | actionDown                                    |
| context | A unique identifier of the widget's instance. |
| payload | A JSON object                                 |

The payload object contains the following members:

| Members | Description                                                                                                  |
|---------|--------------------------------------------------------------------------------------------------------------|
| state   | Only set when the widget has multiple states. The zero-based value contains the current state of the action. |

This API has been introduced in SDK 2.0.

## Action Up

When the user releases his finger from the panel or a function key of AX devices, the package will receive the `actionUp` event.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "actionUp",
    "context": "<uniqueIdentifier>",
    "payload": {
        "state": 0
    }
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | actionUp                                      |
| context | A unique identifier of the widget's instance. |
| payload | A JSON object                                 |

The payload object contains the following members:

| Members   | Description                                                                                                  |
|-----------|--------------------------------------------------------------------------------------------------------------|
| state     | Only set when the widget has multiple states. The zero-based value contains the current state of the action. |

This API has been introduced in SDK 2.0.

## Action Triggered

When the user presses a display view and then releases within it, the package will receive the `actionTriggered` event.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "actionTriggered",
    "context": "<uniqueIdentifier>",
    "payload": {
        "state": 0
    }
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | actionTriggered                               |
| context | A unique identifier of the widget's instance. |
| payload | A JSON object                                 |

The payload object contains the following members:

| Members  | Description                                                                                                  |
|----------|--------------------------------------------------------------------------------------------------------------|
| state    | Only set when the widget has multiple states. The zero-based value contains the current state of the action. |

This API has been introduced in SDK 2.0.

## Widget Appear

The package will receive `wigetWillAppear` event when:
- A user switches profiles that contains the widget.
- A user drags a widget from Widget List to Panel.
- Creator Central is started and load the profile that contains the widget.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "widgetWillAppear",
    "context": "<uniqueIdentifier>",
    "payload": {
        "state": 0,
        "layout": 0,
        "settings": {}
    }
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | widgetWillAppear                              |
| context | A unique identifier of the widget's instance. |
| payload | A JSON object                                 |

The payload object contains the following members:

| Members  | Description                                                                                                  |
|----------|--------------------------------------------------------------------------------------------------------------|
| state    | The zero-based value contains the current state of the action. To non-multi-state widget, it will be zero.   |
| layout   | The zero-based value contains the current layout of the action. To non-multi-layout widget, it will be zero. |
| settings | This JSON object contains data that widget can set and are stored persistently.                              |

This API has been introduced in SDK 2.0.

## Widget Disappear

The package will receive `widgetWillDisappear` event when:
- A user switches profiles.
- A user deletes a widget.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "widgetWillDisappear",
    "context": "<uniqueIdentifier>",
    "payload": {
        "state": 0
    }
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | widgetWillDisappear                           |
| context | A unique identifier of the widget's instance. |
| payload | A JSON object                                 |

The payload object contains the following members:

| Members | Description                                                                                                  |
|---------|--------------------------------------------------------------------------------------------------------------|
| state   | Only set when the widget has multiple states. The zero-based value contains the current state of the action. |

This API has been introduced in SDK 2.0.

## Property View Appear

The package will receive `propertyViewDidAppear` event when the Property View is displayed in the Panel.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "propertyViewDidAppear",
    "context": "<uniqueIdentifier>"
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | propertyViewDidAppear                         |
| context | A unique identifier of the widget's instance. |

This API has been introduced in SDK 2.0.

## Property View Disappear

The package will receive `propertyViewDidDisappear` event when the Property View is removed from the Panel.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "propertyViewDidDisappear",
    "context": "<uniqueIdentifier>"
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | propertyViewDidDisappear                      |
| context | A unique identifier of the widget's instance. |

This API has been introduced in SDK 2.0.4.

## Application Terminate

The package will receive `applicationWillTerminate` event before Creator Central is being terminated. It is a broadcasting message. When package applications receive this message, they have 3 seconds before Creator Central kill them. An app can close resources, save configurations and do other things before shutdown.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "applicationWillTerminate",
    "context": "<uniqueIdentifier>"
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | applicationWillTerminate                      |
| context | A unique identifier of the widget's instance. |

This API has been introduced in SDK 2.0.5.

## On Widget Title Arrived

The package will receive `didReceiveWidgetTitle` event when:
- A [getWidgetTitle](Send-Events-To-Creator-Central#get-widget-title) event is sent.
- A user changes the title of the widget.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "didReceiveWidgetTitle",
    "context": "<uniqueIdentifier>",
    "payload": [ ]
}
```

| Members | Description                                     |
|---------|-------------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.        |
| event   | didReceiveWidgetTitle                           |
| context | A unique identifier of the widget's instance.   |
| payload | A JSON data contains the array of widget title. | 

This API has been introduced in SDK 2.0.2.

## On Widget Icon Arrived

The package will receive `didReceiveWidgetIcon` event when:
- A [getWidgetIcon](Send-Events-To-Creator-Central#get-widget-icon) event is sent.
- A user changes the icon of the widget.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "didReceiveWidgetIcon",
    "context": "<uniqueIdentifier>",
    "payload": [ ]
}
```

| Members | Description                                    |
|---------|------------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.       |
| event   | didReceiveWidgetIcon                           |
| context | A unique identifier of the widget's instance.  |
| payload | A JSON data contains the array of widget icon. | 

This API has been introduced in SDK 2.0.2.

## On Widget Title Style Arrived

The package will receive `didReceiveFontAttribute` event when:
- A [getFontAttribute](Send-Events-To-Creator-Central#get-widget-title-style) event is sent.
- A user changes the font attribute manually.

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "didReceiveFontAttribute",
    "context": "<uniqueIdentifier>",
    "payload": {
        "family": "Arial",
        "size": 13,
        "color": "#ff8000",
        "hAlignment": "center",
        "bold": false,
        "italic": false,
        "underLine": false
    }
}
```

| Members | Description                                    |
|---------|------------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.       |
| event   | didReceiveFontAttribute                        |
| context | A unique identifier of the widget's instance.  |
| payload | A JSON data contains the attributes of widget. | 

This API has been introduced in SDK 2.0.2.

## On Package Message Arrived

The package will receive a `sendToPackage` event when the property view sends a [sendToPackage](Send-Events-To-Creator-Central#send-to-package) event:

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "sendToPackage",
    "context": "<uniqueIdentifier>",
    "payload": { }
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | sendToPackage                                 |
| context | A unique identifier of the widget's instance. |
| payload | A JSON data                                   |

When the package received this event, it will change the properties or data of a specific widget based on the JSON object.

This API has been introduced in SDK 2.0.

# Events can be received in Property View only

## On Property Message Received

The property view will receive a `sendToPropertyView` event when the package sends a [sendToPropertyView](Send-Events-To-Creator-Central#send-to-property-view) event:

``` json
{
    "widget": "com.avermedia.example.widget1",
    "event": "sendToPropertyView",
    "context": "<uniqueIdentifier>",
    "payload": { }
}
```

| Members | Description                                   |
|---------|-----------------------------------------------|
| widget  | The widget's UUID in PackageConfig.json.      |
| event   | sendToPropertyView                            |
| context | A unique identifier of the widget's instance. |
| payload | A JSON data                                   |

This API has been introduced in SDK 2.0.
