# enaio® webclient demo dashlet

## License

Copyright 2023 OPTIMAL SYSTEMS GmbH

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

```
http://www.apache.org/licenses/LICENSE-2.0
```

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

## Documentation

Please visit our official [Dashlet API](https://help.optimal-systems.com/enaio_develop/display/WEB/5.+Dashlet+API) documentation for more information about developing and integrating dashlets into enaio® webclient.

## Introduction

In the enaio® webclient, from version 10.0 Service Release 2, we provide you with the option of integrating customer-specific and freely configurable areas - so-called dashlets. Dashlets support you in the implementation of a wide variety of business processes and scenarios by making them available as additional information and interaction options for users, depending on the context.

For the preview area, in which the content and detailed previews are currently displayed, you can configure individual dashlets that, for example, integrate other information sources with the help of so-called dashlet services (e.g. websites such as Wikipedia or Google Maps). Alternatively, you can integrate complete web applications such as the enaio® documentviewer.

## Abstraction Library for Dashlet Communication (new)

Abstraction Library is a critical component of this project designed to facilitate seamless communication between the dashlet and both the enaio® webclient and enaio® richclient. This library, available as an npm package accessible [here](https://www.npmjs.com/package/@enaio-client/communication-library), serves as a foundational bridge, enhancing interaction between the dashlet and the enaio® platforms.

### Purpose

The Abstraction Library is primarily intended to simplify and streamline the process of communication between the dashlet  and both the enaio® webclient and enaio® richclient. By adopting this library, the integration of the dashlet into both platforms becomes a cohesive and straightforward endeavor, all while maintaining a unified codebase.

## Events

The enaio® webclient works on an event basis. The individual events are shown in an overview below. Details about each event can then be found on the respective event subpage. Below are the currently available events:

### onInit

The onInit event is triggered every time the dashlet is activated and thus made visible. The payload of the event contains information about the current status, which enables the dashlet to initialize itself directly without having to call many methods afterwards.

You can find more information about this event on our [documentation page](https://help.optimal-systems.com/enaio_develop/display/WEB/onInit).

### onUpdate

The onUpdate event is triggered every time the object selection has changed in the enaio® webclient or richclient. It contains the same properties as the onInit event.

You can find more information about this event on our [documentation page](https://help.optimal-systems.com/enaio_develop/display/WEB/onUpdate).

## Methods

Dashlets can control the enaio® webclient or richclient and trigger actions. In the enaio® webclient the communication is done via the browser API postMessage [window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage), in the enaio® richclient via the object `window.osClient`, except that the outcome of createNew arrives as a web message and the events as calls of the global functions `osDashletInit` and `onInit`. To simplify the communication the abstraction library is encapsulating this and provide the currently available asynchronous methods:

For more information on methods, see our [documentation page](https://help.optimal-systems.com/enaio_develop/display/WEB/5.4+Dashlet-Methoden).

### Open location

The openLocation method is used to call the enaio® webclient's Open Location scripting method, which opens the location (or a location selection if there are several possible locations) for the DMS object transferred as a parameter. In the enaio® richclient the library calls osjxOpenObject when you pass the objectTypeId of a folder, and osjxOpenLocation otherwise.

### Open index data

Using the method openIndexData, the scripting method Show Indexdata or Edit Indexdata of the enaio® webclient is called, which opens the index data mask for the DMS object transferred as a parameter. In the enaio® richclient the library calls osjxOpenDataSheet, read-only for Show Indexdata.

### Get selected objects

The getSelectedObjects method is used to query the currently selected objects. If no objects are selected or no hit list is currently displayed, an empty list is returned.

Please visit our official [Dashlet API](https://help.optimal-systems.com/enaio_develop/display/WEB/5.+Dashlet+API) documentation for more information about developing and integrating dashlets into enaio® webclient.

### Refresh hit list objects

The refreshHitListObjects method is used to refresh one or more objects in an open hit list. To demo this feature; open any hit list, then open a second tab and modifiy an object's index data which is displayed in the hit list. Return to the first tab's hit list and press the refresh hit list button. The modified data should be updated.

Please visit our official [Dashlet API](https://help.optimal-systems.com/enaio_develop/display/WEB/5.+Dashlet+API) documentation for more information about developing and integrating dashlets into enaio® webclient.

### Open hit list by ids

The openHitListByIds method is used to be able to display a mixed hit list with freely selected objects.

From communication library version 2.0.8 the hit list is opened in the current tab (`inNewTab: false`, which is also the default) without waiting for an answer from the enaio® webclient. The returned promise therefore resolves as soon as the request has been handed over, and errors reported by the webclient no longer reach the caller. The reason is that the view change can destroy the dashlet iframe before an answer could be delivered, which previously left the promise unresolved forever. Opening in a new tab (`inNewTab: true`) and the enaio® richclient are unchanged and still report errors. The panel „Trefferliste nach ID öffnen“ of this demo dashlet shows the outcome of the call and remembers the last call across the view change, so the behaviour can be observed without developer tools.

Please visit our official [Dashlet API](https://help.optimal-systems.com/enaio_develop/display/WEB/openHitListByIds) documentation for more information about developing and integrating dashlets into enaio® webclient.

### Create new

The createNew method opens the create form of the enaio® webclient or richclient for a new folder, register or document, pre-filled with the values handed over. The user then checks the form and saves or cancels it. The returned promise only tells whether the enaio® webclient or richclient accepted the request; the outcome of the creation arrives later as an objectCreation event at the callback registered with registerOnObjectCreationCallback, carrying the requestId of the call. The method is available from communication library version 2.0.8 in dashlets of the enaio® webclient and from version 2.0.9 in dashlets of the enaio® richclient 13.0 and later; older richclients, modal dialogs and older webclients answer with the errorCode `NOT_SUPPORTED`.

The panel „Neu anlegen“ of this demo dashlet takes the call as editable JSON and an optional file for a document; the button „Standort übernehmen“ sets `parentId` to the folder or register the enaio® webclient or richclient currently reports. It shows whether the client accepted the call and every outcome the client sends, each with its requestId. A refused call rejects the promise and also arrives as an outcome with the creationState "error", so the demo shows it once, from the callback; rejections that never reach the callback, such as `NOT_SUPPORTED`, it shows from the promise. The enaio® webclient or richclient sends an outcome only to the dashlet that made the call, and in the webclient a dashboard dashlet that is reloaded after the form receives it after its next onInit, so the dashlet needs neither storage nor its own matching. To see which copy received an outcome, register the demo twice with different titles, for example "Demo A" and "Demo B"; in the webclient register the URI without "?": with a "?" the webclient reloads the dashlet with new URL parameters on every change of the selection instead of sending onUpdate, and the rows shown so far are lost.

Until createNew is part of the official Dashlet API documentation, please visit the [readme of the communication library](https://www.npmjs.com/package/@enaio-client/communication-library/v/2.0.9-rc1) for its parameters and outcomes.

### Installation

1. **Clone the Repository**
    ```sh
    git clone https://github.com/OPTIMALSYSTEMS/enaio-webclient-demo-dashlet.git
    ```

2. **Navigate to the Project Directory**
    ```sh
    cd enaio-webclient-demo-dashlet
    ```

3. **Install Necessary Packages**
    ```sh
    npm install
    ```
4. **Start The Project**
    ```sh
    npm start
    ```
Voilà! You're primed to launch the project.