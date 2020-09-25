**The first steps of the add-on update are all carried out in Thunderbird 68. The switch to Thunderbird 78 is only in the very last part!**

## chrome.manifest

First you need to check the content of your legacy `chrome.manifest` file. The following entries may remain for now:

* `content`
* `locale`
* `resource`
* `overlay`
* `style`

Entries like `category`, `interfaces`, `component` and `contract` have to be replaced by JavaScript implementations. The [update guide](https://developer.thunderbird.net/add-ons/updating/tb78#replacing-chrome-manifest) contains information on how to do that. 

The `skin` entries must also be removed, its former usage can be replaced by `content` or `resource` entries. For example the Quicktext add-on replaced its `skin` entries

```
skin      quicktext-shared  classic/1.0  chrome/skin/shared/
skin      quicktext         classic/1.0  chrome/skin/aero/    os=WINNT
skin      quicktext         classic/1.0  chrome/skin/linux/   os=Linux 
skin      quicktext         classic/1.0  chrome/skin/mac/     os=Darwin 
```

by the following `resource` entries:

```
resource  quicktext-shared  classic/1.0  chrome/skin/shared/
resource  quicktext         classic/1.0  chrome/skin/aero/    os=WINNT
resource  quicktext         classic/1.0  chrome/skin/linux/   os=Linux 
resource  quicktext         classic/1.0  chrome/skin/mac/     os=Darwin 
```

It also replaced the former usage of `chrome://quicktext/skin/` by `resource://quicktext/` and also 
`chrome://quicktext-shared/skin/` by `resource://quicktext-shared/`. 

**Note:** _We are currently evaluating, how to handle multiple defined skin folders, e.g. entries in chrome.manifest which are not only defining the standard skin package `classic/1.0`._

Make sure your add-on is still working in Thunderbird 68 after this first step has been completed. Check all usages of icons and if all XUL documents work as expected.

## manifest.json

Copy the WindowListener API files ([`schema.json` and `implementation.js`](https://github.com/thundernest/addon-developer-support/tree/master/wrapper-apis/WindowListener)) from the addon-developer-support repository into your add-on and define their locations by adding an `experiment_apis` entry to your `manifest.json` file:

```
  "experiment_apis": {
    "WindowListener": {
      "schema": "api/WindowListener/schema.json",
      "parent": {
        "scopes": ["addon_parent"],
        "paths": [["WindowListener"]],
        "script": "api/WindowListener/implementation.js"
      }
    }
  }
```
You can just copy the above into your `manifest.json` file. Further background information can be found in the [official WebExtension documentation](https://thunderbird-webextensions.readthedocs.io/en/latest/how-to/experiments.html).

Add an empty `background.js` file to your add-on and define its location by adding a `background` entry to your `manifest.json` file.

```
  "background": {
    "scripts": [
      "background.js"
    ]
  }
```
  
Remove the `legacy` entry from your `manifest.json` file. Your legacy `chrome.manifest` file is now ignored, so your add-on will still load but will not do anything anymore. In the next step, we will use the WindowLister API to get it functioning again.

## background.js

**Note:** _Many of the WebExtension APIs are asynchronous which means they return a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) and not an actual value. The simplest way to deal with Promises and asynchronous function calls is to `await` them. For that to work, the code of your background script must be wrapped inside an asynchronous function:_

```
(async () => {

 ...

})()
```

_or this old school variant:_

```
async function main() {

  ...

}

main()
```

In the asynchronous wrapper in your background script we will need to call a few methods from the WindowListener API. The order in which they are introduced in this section must also be the order in which they have to be executed. 

### WindowListener.registerDefaultPrefs()

Load the default values of your preferences by specifing the relative location of your default file from the root of your add-on:

```
messenger.WindowListener.registerDefaultPrefs("defaults/preferences/preferences.js")
```
**Note:** _Not needed if your add-on does not use a default preference file._

### WindowListener.registerChromeUrl()

Register the `content`, `resource` and `locale` entries from your legacy `chrome.manifest` via a call to `registerChromeUrl()`. 

If you used flags, for example for the operating system, you manually have to evaluate those flags now and register the correct entries. Use the `runtime` API to get information about the used OS:

```
let { os } = await messenger.runtime.getPlatformInfo();

// Map the return values of getPlatformInfo() to the
// used folder names.
let osResourcePath;
switch (os) {
  case "mac":
    osResourcePath = "chrome/skin/mac/";
    break;
  case "linux":
  case "openbsd":
    osResourcePath = "chrome/skin/linux/";
    break;
  case "win": 
  default:
    osResourcePath = "chrome/skin/aero/";
    break;
}
```

Otherwise, you can copy your entries 1-to-1 but have to turn them into an array of arrays as shown in the example taken from the Quicktext add-on:

```
messenger.WindowListener.registerChromeUrl([ 
  ["content",  "quicktext",           "chrome/content/"],
  ["resource", "quicktext-shared",    "chrome/skin/shared/"],
  ["resource", "quicktext",           osResourcePath ],
  ["locale",   "quicktext", "en-US",  "chrome/locale/en-US/"],
  ["locale",   "quicktext", "ca",     "chrome/locale/ca/"],
  ["locale",   "quicktext", "de",     "chrome/locale/de/"],
  ["locale",   "quicktext", "es-MX",  "chrome/locale/es-MX/"],
  ["locale",   "quicktext", "es",     "chrome/locale/es/"],
  ["locale",   "quicktext", "fr",     "chrome/locale/fr/"],
  ["locale",   "quicktext", "hu-HU",  "chrome/locale/hu-HU/"]
);
```
The `overlay` and `style` entries are not handled here but in the `registerWindow()` section introduced below. 

### WindowListener.registerOptionsPage()

If your options page was defined in the removed `legacy` entry in your `manifest.json` file, you can re-register it via a call to:

```
  messenger.WindowListener.registerOptionsPage("chrome://quicktext/content/options.xul")
```
This re-adds an entry for your add-on to the add-on options menu. The icon defined in your `manifest.json` file will be used for the iconic menuitem. If you have not already defined icons in your `manifest.json` file, add an icon entry like the following one:

```
"icons": {
    "16": "content/skin/icon16.png"
    "32": "content/skin/icon32.png"
  }
```
If defined, the 16px icon is used. Otherwise a downscaled version of the smalest available icon is used. 

### WindowListener.registerWindow()

Add a call to `registerWindow()` to your background script for each `style` or `overlay` entry of your legacy `chrome.manifest` file
```
overlay chrome://messenger/content/messenger.xul chrome://quicktext/content/messenger.xul
style chrome://messenger/content/messenger.xul chrome://quicktext/content/messenger.css
```

Each window URL may only be registered *once* and for each window URL only one JavaScript file may be registered. If you had defined multiple overlays and/or styles for the same window URL, you have to load all those items from the injected JavaScript file now (explained in the [next section](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-JavaScript-Injection)).

Example taken from the Quicktext add-on:

```
messenger.WindowListener.registerWindow(
    "chrome://messenger/content/messenger.xul", 
    "chrome://quicktext/content/scripts/messenger.js");
```
**Note:** _The `chrome.manifest` file supported flags to load overlays and styles depending on OS, application ID and application version. You may either use the [`runtime`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime#Functions) API here to determine these values and register the appropriate files, or you can register just one file and check `Services.appinfo.OS`, `Services.appinfo.ID` and `Services.appinfo.version` in the injected JavaScript file and load your content accordingly._

### WindowListener.registerShutdownScript()

Whenever legacy overlay add-ons were disabled, uninstalled or updated, Thunderbird had to be restarted. This is different now for MailExtensions: They can be disabled, removed and updated restartless. So whenever your addon shuts down, you have to manually clean up. Most of the UI cleanup is happening in the `onUnload` function of your injected JavaScript files. The WindowListener API will automatically unregister all chrome URLs and will unload and flush all custom JSMs loaded by your add-on. If your add-on is doing anything beyond that, you need to manually take care of it in a shutdown script. Examples of such advanced registrations are:
* [observers](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIObserverService)
* [custom autocomplete components](https://github.com/jobisoft/TbSync/blob/master/content/modules/abAutoComplete.js#L34-L59)
* other custom XPCOM componets

The following example shows the registration of a shutdown script for the Quicktext add-on:

```
messenger.WindowListener.registerShutdownScript("chrome://quicktext/content/scripts/shutdown.js")
```

### WindowListener.startListening()

This call actually enables the window listener.

```
messenger.WindowListener.startListening();
```
