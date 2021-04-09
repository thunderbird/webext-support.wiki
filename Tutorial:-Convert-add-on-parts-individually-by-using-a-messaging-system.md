After accompanying many developers through the conversion process, we realized that the simplest strategy is to use a messaging system between the WebExtension background page and privileged scripts executed by the WindowListener API.

The concept for Experiment-to-Background notifications is as follows:
* a legacy function call inside a privileged Experiment script is replaced by a notification to the WebExtension background page, for example `window.open()`
* the registered notification listener in the background page can execute a WebExtension API call, for example `messenger.windows.create()`
* once all actions related to that function call are finished, the notification listener in the WebExtension background page returns and the privileged Experiment script continues to run
* only elements related to that single call have to be converted in this step, for example converting the page loaded by `window.open()` from XUL/XHTML to HTML

NotifyTools also support Background-to-Experiment notifications:
* a WebExtension listener (for example `messenger.commands.onCommand`) is notifying a privileged Experiment script to execute an action
* once all actions related to that function call are finished, the notification listener in the Experiment returns to the WebExtension background page 

The Background-to-Experiment notification allows executing code which has not yet been cleanly carved out of the WindowListener blob into its own dedicated Experiment (which could be called from the WebExtension background page directly).

![](https://user-images.githubusercontent.com/5830621/111921572-90db8d80-8a95-11eb-8673-4e1370d49e4b.png)

This allows to move code segments from scripts loaded by the WindowListener API into the WebExtension background script without the need to change everything at once.

To be able to use this messaging concept, update your [WindowListener API](https://github.com/thundernest/addon-developer-support/tree/master/wrapper-apis/WindowListener) to at least v1.45 and include the [notifyTools.js](https://github.com/thundernest/addon-developer-support/tree/master/scripts/notifyTools) in the privileged scripts which should send or receive notifications.

This concept is similar to [runtime.sendMessage()](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/sendMessage) and the [runtime.onMessage](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessage) event for sending messages between different parts of the WebExtension.

## Examples

### Open the options page

One of the first things you can do is to replace your options page by a WebExtension HTML options page, which is registered using the [options_ui](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/options_ui) manifest key. After you have done that, your legacy code cannot open the options dialog anymore, but it can send a notification to the background:

```
notifyTools.notifyBackground({command: "openOptions"})
```

The `onNotifyBackground` event listener in the background page needs to handle that request:

```
messenger.WindowListener.onNotifyBackground.addListener(async (info) => {
  switch (info.command) {
    case "openOptions":
      messenger.runtime.openOptionsPage();
      break;
  }
});
```

### Requesting a value from a WebExtension API

The `notifyTools.notifyBackground()` method can also return values. You can pipe WebExtension API request through a notification as follows:

```
let plattformInfo = notifyTools.notifyBackground({command: "getPlatformInfo"})
```

The listener in the background page needs to handle the request:

```
messenger.WindowListener.onNotifyBackground.addListener(async (info) => {
  switch (info.command) {
    case "getPlatformInfo":
      return await messenger.runtime.getPlatformInfo();
      break;
  }
});
```

### Keeping all state information in the background page

Since now all areas of the add-on can access information stored in the background page, any state information can be moved into the background page. This will make it easier to migrate away from legacy JSM (and their shared scope).