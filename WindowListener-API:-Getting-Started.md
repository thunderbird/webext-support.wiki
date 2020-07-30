**The first steps of the add-on update are all carried out in Thunderbird 68. The switch to Thunderbird 78 is only in the very last part!**

## chrome.manifest

First you need to check the content of your legacy `chrome.manifest` file. The following entries may remain for now:

* `content`
* `locale`
* `overlay`
* `style`

Entries like `category`, `interfaces`, `component` and `contract` have to be replaced by JavaScript implementations. The [update guide](https://developer.thunderbird.net/add-ons/updating/tb78#replacing-chrome-manifest) contains information on how to do that. 

The `skin` and `resource` entries must also be removed, its former usage can be replaced by the `content` entry. For example the QuickFolders add-on had to remove the following entries:
```
skin quickfolders  classic/1.0 skin/
resource quickfolders  chrome://quickfolders/content/
```
The `resource` entry is just an alias, so you can replace its usage by the content URL it is pointing to. To access the skin folder after its `skin` entry has been removed, move it into the content folder and access it via the content URL. The former usage of `chrome://quickfolders/skin/` has to be replaced by `chrome://quickfolders/content/skin/`. 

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

In the background script we will need to call a few methods from the WindowListener API. The order in which they are introduced in this section must also be the order in which they have to be executed by your background script.

### WindowListener.registerDefaultPrefs()

Load the default values of your preferences by specifing the relative location of your default file from the root of your add-on:

```
messenger.WindowListener.registerDefaultPrefs("defaults/preferences/preferences.js")
```
**Note:** _Not needed if your add-on does not use a default preference file._

### WindowListener.registerChromeUrl()

Register the `content` and `locale` entries from your legacy `chrome.manifest` via a call to `registerChromeUrl()` in your background script. You can copy your entries 1-to-1 but have to turn them into an array of arrays as shown in the example taken from the QuickFolders add-on:

```
messenger.WindowListener.registerChromeUrl([ 
  ["content", "quickfolders",           "chrome/content/"],
  ["locale",  "quickfolders", "en-US",  "chrome/locale/en-US/"],
  ["locale",  "quickfolders", "ca",     "chrome/locale/ca/"],
  ["locale",  "quickfolders", "de",     "chrome/locale/de/"],
  ["locale",  "quickfolders", "es-MX",  "chrome/locale/es-MX/"],
  ["locale",  "quickfolders", "es",     "chrome/locale/es/"],
  ["locale",  "quickfolders", "fr",     "chrome/locale/fr/"],
  ["locale",  "quickfolders", "hu-HU",  "chrome/locale/hu-HU/"],
  ["locale",  "quickfolders", "it",     "chrome/locale/it/"],
  ["locale",  "quickfolders", "ja-JP",  "chrome/locale/ja-JP/"],
  ["locale",  "quickfolders", "nl",     "chrome/locale/nl/"],
  ["locale",  "quickfolders", "pl",     "chrome/locale/pl/"],
  ["locale",  "quickfolders", "pt-BR",  "chrome/locale/pt-BR/"],
  ["locale",  "quickfolders", "ru",     "chrome/locale/ru/"],
  ["locale",  "quickfolders", "sl-SI",  "chrome/locale/sl-SI/"],
  ["locale",  "quickfolders", "sr",     "chrome/locale/sr/"],
  ["locale",  "quickfolders", "sv-SE",  "chrome/locale/sv-SE/"],
  ["locale",  "quickfolders", "vi",     "chrome/locale/vi/"],
  ["locale",  "quickfolders", "zh-CN",  "chrome/locale/zh-CN/"],
  ["locale",  "quickfolders", "zh-CHS", "chrome/locale/zh-CN/"],
  ["locale",  "quickfolders", "zh",     "chrome/locale/zh/"],
  ["locale",  "quickfolders", "zh-CHT", "chrome/locale/zh/"],
  ["locale",  "quickfolders", "zh-TW",  "chrome/locale/zh/"]
]);
```
The `overlay` and `style` entries are not handled here but in the `registerWindow()` section introduced below. 

### WindowListener.registerOptionsPage()

If your options page was defined in the removed `legacy` entry in your `manifest.json` file, you can re-register it via a call to:

```
  messenger.WindowListener.registerOptionsPage("chrome://quickfolders/content/options.xul")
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
overlay chrome://messenger/content/messenger.xul chrome://quickfolders/content/messenger.xul
style chrome://messenger/content/messenger.xul chrome://quickfolders/content/messenger.css
```

Each window URL may only be registered *once* and for each window URL only one JavaScript file may be registered. If you had defined multiple overlays and/or styles for the same window URL, you have to load all those items from the injected JavaScript file now (explained in the [next section](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-JavaScript-Injection)).

Example taken from the QuickFolders add-on:

```
messenger.WindowListener.registerWindow(
    "chrome://messenger/content/messenger.xul", 
    "chrome://quickfolders/content/scripts/messenger.js");
```
**Note:** _The `chrome.manifest` file supported flags to load overlays and styles depending on OS, application ID and application version. You need to check these things manually now in the injected JavaScript file using `Services.appinfo.OS`, `Services.appinfo.ID` and `Services.appinfo.version` and load your content accordingly._

### WindowListener.registerShutdownScript()

Whenever legacy overlay add-ons were disabled, uninstalled or updated, Thunderbird had to be restarted. This is different now for MailExtensions: They can be disabled, removed and updated restartless. So whenever your addon shuts down, you have to manually clean up. Most of the UI cleanup is happening in the `onUnload` function of your injected JavaScript files. The WindowListener API will automatically unregister all chrome URLs and will unload and flush all custom JSMs loaded by your add-on. If your add-on is doing anything beyond that, you need to manually take care of it in a shutdown script. Examples of such advanced registrations are:
* [observers](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIObserverService)
* [custom autocomplete components](https://github.com/jobisoft/TbSync/blob/master/content/modules/abAutoComplete.js#L34-L59)
* other custom XPCOM componets

The following example shows the registration of a shutdown script for the QuickFolders add-on:

```
messenger.WindowListener.registerShutdownScript("chrome://quickfolders/content/scripts/shutdown.js")
```

### WindowListener.startListening()

This call actually enables the window listener.

```
messenger.WindowListener.startListening();
```
