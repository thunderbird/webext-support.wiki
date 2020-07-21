**In this first part we are still using Thunderbird 68 while updating the add-on.**

## chrome.manifest

First you need to check the content of your legacy `chrome.manifest` file. The following entries may remain for now:

* content
* locale
* overlay
* style

Entries like `category`, `interfaces`, `component` and `contract` have to go. The [update guide](https://developer.thunderbird.net/add-ons/updating/tb78#replacing-chrome-manifest) contains information on how to get rid of these. The following entries should be replaced by `content` entries:

* skin
* resource

Make sure your add-on is still working after this first step in Thunderbird 68.

## manifest.json

Copy the WindowListener API files ([`schema.json` and `implementation.js`](https://github.com/thundernest/addon-developer-support/tree/master/wrapper-apis/WindowListener)) from the addon-developer-support repository into your add-on and define their locations by adding an `experiment_apis` entry to your `manifest.json` file:

```
  "experiment_apis": {
    "WindowListener": {
      "schema": "api/WindowListener/schema.json",
      "parent": {
        "scopes": ["addon_parent"],
        "paths": [["WindowListener"]],
        "events": ["startup"],
        "script": "api/WindowListener/implementation.js"
      }
    }
  }
```

Add an empty `background.js` file to your add-on and define its location by adding a `background` entry to your `manifest.json` file.

```
  "background": {
    "scripts": [
      "background.js"
    ]
  },
  ```
  
Remove the `legacy` entry from your `manifest.json` file. Your legacy `chrome.manifest` file is now ignored and your add-on is not doing anything anymore. 

## background.js

In the background script we will need to call a few methods from the WindowListener API. The order in which they are introduced in this section must also be the order in which they have to be executed by your background script.

### WindowListener.registerDefaultPrefs()

Load the default values of your preferences by specifing the relative location of your default file from the root of your extension:

```
  messenger.WindowListener.registerDefaultPrefs("defaults/preferences/preferences.js")
```

### WindowListener.registerChromeUrl()

Register the `content` and `locale` entries from your legacy `chrome.manifest` via a call to `registerChromeUrl()` in your background script. Example taken from the QuickFolders add-on:

```
messenger.WindowListener.registerChromeUrl([ 
  ["content", "quickfolders", "chrome/content/"],
  ["locale",   "quickfolders", "en-US",  "chrome/locale/en-US/"],
  ["locale",   "quickfolders", "ca",     "chrome/locale/ca/"],
  ["locale",   "quickfolders", "de",     "chrome/locale/de/"],
  ["locale",   "quickfolders", "es-MX",  "chrome/locale/es-MX/"],
  ["locale",   "quickfolders", "es",     "chrome/locale/es/"],
  ["locale",   "quickfolders", "fr",     "chrome/locale/fr/"],
  ["locale",   "quickfolders", "hu-HU",  "chrome/locale/hu-HU/"],
  ["locale",   "quickfolders", "it",     "chrome/locale/it/"],
  ["locale",   "quickfolders", "ja-JP",  "chrome/locale/ja-JP/"],
  ["locale",   "quickfolders", "nl",     "chrome/locale/nl/"],
  ["locale",   "quickfolders", "pl",     "chrome/locale/pl/"],
  ["locale",   "quickfolders", "pt-BR",  "chrome/locale/pt-BR/"],
  ["locale",   "quickfolders", "ru",     "chrome/locale/ru/"],
  ["locale",   "quickfolders", "sl-SI",  "chrome/locale/sl-SI/"],
  ["locale",   "quickfolders", "sr",     "chrome/locale/sr/"],
  ["locale",   "quickfolders", "sv-SE",  "chrome/locale/sv-SE/"],
  ["locale",   "quickfolders", "vi",     "chrome/locale/vi/"],
  ["locale",   "quickfolders", "zh-CN",  "chrome/locale/zh-CN/"],
  ["locale",   "quickfolders", "zh-CHS", "chrome/locale/zh-CN/"],
  ["locale",   "quickfolders", "zh",     "chrome/locale/zh/"],
  ["locale",   "quickfolders", "zh-CHT", "chrome/locale/zh/"],
  ["locale",   "quickfolders", "zh-TW",  "chrome/locale/zh/"]
]);
```
### WindowListener.registerWindow()

For each `style` or `overlay` entry of your legacy `chrome.manifest` file, add a call to `registerWindow()` to your background script. Example taken from the QuickFolders add-on:

```
messenger.WindowListener.registerWindow(
    "chrome://messenger/content/messenger.xul", 
    "chrome://quickfolders/content/scripts/messenger.js");
```

Each window (or better URL) may only be registered *once* and for each window only one JavaScript file may be registered. If you had multiple overlays and/or styles for the same window, you have to trigger all those things from that single JavaScript file now (explained below).

So instead of overlaying, this will register a JavaScript file, which will be loaded into the given windows and it will be executed in the old "legacy" privileged scope. The WindowListener API expects that these JavaScript files implement the functions `onLoad()` and `onUnload()` and calls these when the window is opened (or the add-on is being activated while the window is already open) and when the window is closed (or while the add-on is being deactivated, while the window is open).

### WindowListener.startListening()

The WindowListener API is not loading the registered scripts directly into the window object of the opened windows, but into a dedicated object of its own to prevent scope collisions between different add-ons. The name of that object is defined in the call to `startListening()`, which actually enables the window listener. Example taken from QuickFolders add-on:

```
messenger.WindowListener.startListening("QF");
```

### WindowListener.registerShutdownScript()

When the add-on shuts down, there might be additional things your add-on needs to do to clean up behind itself. The most important thing to mention is unloading any custom JSM and flushing the cache. More details on why this is needed are given in the [Lifecycle section of the Experiments Guide](https://developer.thunderbird.net/add-ons/updating/tb78/experiments#managing-your-experiments-lifecycle).

If you register a shutdown script, it will be executed on add-on shutdown.