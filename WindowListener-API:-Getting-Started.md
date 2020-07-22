**The first steps of the add-on update are all carried out in Thunderbird 68. The switch to Thunderbird 78 is only in the very last part!**

## chrome.manifest

First you need to check the content of your legacy `chrome.manifest` file. The following entries may remain for now:

* content
* locale
* overlay
* style

Entries like `category`, `interfaces`, `component` and `contract` have to be replaced by JavaScript implementations. The [update guide](https://developer.thunderbird.net/add-ons/updating/tb78#replacing-chrome-manifest) contains information on how to do that. The following entries should be replaced by `content` entries:

* skin
* resource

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
You can just copy the above into your manifest.json file. Further background information can be found in the [official WebExtension Documentation](experiments).

Add an empty `background.js` file to your add-on and define its location by adding a `background` entry to your `manifest.json` file.

```
  "background": {
    "scripts": [
      "background.js"
    ]
  },
```
  
Remove the `legacy` entry from your `manifest.json` file. Your legacy `chrome.manifest` file is now ignored, so your add-on will still load but will not doing anything anymore. In the next step, we will use the WindowLister API to get it functioning again.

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

### WindowListener.registerOptionsPage()

Add an entry to the add-on options menu. The 16px icon defined in the `manifest.json` file will be used for the iconic menuitem. It should be possible to just use the options page formally defined in the legacy entry of the `manifest.json`file:

```
  messenger.WindowListener.registerOptionsPage("chrome://quickfolders/content/options.xul")
```
*Note: Do not use an `options_ui` entry in your `manifest.json` file, if an options page has been registered using the WindowListener. In Thunderbird 68 a second add-on option menu will be added by this option, because the API should not mess with core components, and this API has been designed for Thunderbird 78.*


### WindowListener.registerWindow()

For each `style` or `overlay` entry of your legacy `chrome.manifest` file, add a call to `registerWindow()` to your background script. Example taken from the QuickFolders add-on:

```
messenger.WindowListener.registerWindow(
    "chrome://messenger/content/messenger.xul", 
    "chrome://quickfolders/content/scripts/messenger.js");
```

Each window (or better URL) may only be registered *once* and for each window only one JavaScript file may be registered. If you had multiple overlays and/or styles for the same window, you have to trigger all those things from that single JavaScript file now (explained in the [next section](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-JavaScript-Injection)).

### WindowListener.startListening()

The WindowListener API is not loading the registered scripts directly into the window object of the opened windows, but into a dedicated object of its own to prevent scope collisions between different add-ons. The name of that injected object is defined in the call to `startListening()`. This call actually enables the window listener. The following example is taken from the QuickFolders add-on, defining the name of the injected object as _QF_. All of the registered JavaScript files will be loaded into `window.QF`:

```
messenger.WindowListener.startListening("QF");
```

### WindowListener.registerShutdownScript()

When the add-on shuts down, there might be additional things your add-on needs to do to clean up behind itself. The most important thing to mention is unloading any custom JSM and flushing the cache. More details on why this is needed are given in the [Lifecycle section of the Experiments Guide](https://developer.thunderbird.net/add-ons/updating/tb78/experiments#managing-your-experiments-lifecycle).

If you register a shutdown script, it will be executed on add-on shutdown.