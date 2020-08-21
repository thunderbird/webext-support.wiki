**The first steps of the add-on update are all carried out in Thunderbird 68. The switch to Thunderbird 78 is only in the very last part!**

## chrome.manifest

First you need to check the content of your legacy `chrome.manifest` file. The following entries may remain for now:

* `content`
* `locale`
* `resource`

Entries like `category`, `interfaces`, `component`, `contract`, `overlay` and `style` where already not supported by bootstrapped add-ons and should not exist in your `chrome.manifest` file. The `skin` entries must also be removed, its former usage can be replaced by `content` or `resource` entries. For example the [Quicktext add-on replaced](https://github.com/jobisoft/quicktext/commit/6316f2e6aa48bd2062976b28a7ac00154477772e) its `skin` entry:

```
skin      quicktext  classic/1.0  chrome/skin/
```

by the following `resource` entry:

```
resource  quicktext               chrome/
```

and replaced the former usage of `chrome://quicktext/skin/` by `resource://quicktext/skin/`. 

**Note:** _We are currently evaluating, how to handle multiple defined skin folders, e.g. entries in chrome.manifest which are not only defining the standard skin package `classic/1.0`._

Make sure your add-on is still working in Thunderbird 68 after this first step has been completed. Check all usages of icons and if all XUL documents work as expected.

## manifest.json

Copy the BootstrapLoader API files ([`schema.json` and `implementation.js`](https://github.com/thundernest/addon-developer-support/tree/master/wrapper-apis/BootstrapLoader)) from the addon-developer-support repository into your add-on and define their locations by adding an `experiment_apis` entry to your `manifest.json` file:

```
  "experiment_apis": {
    "BootstrapLoader": {
      "schema": "api/BootstrapLoader/schema.json",
      "parent": {
        "scopes": ["addon_parent"],
        "paths": [["BootstrapLoader"]],
        "script": "api/BootstrapLoader/implementation.js"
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
  },
```
  
Remove the `legacy` entry from your `manifest.json` file. Your legacy `chrome.manifest` file is now ignored, so your add-on will still load but will not do anything anymore. In the next step, we will use the BootstrapLoader API to get it functioning again.

## background.js

In the background script we will need to call a few methods from the BootstrapLoader API. The order in which they are introduced in this section must also be the order in which they have to be executed by your background script.

### BootstrapLoader.registerChromeUrl()

Register the `content` and `locale` entries from your legacy `chrome.manifest` via a call to `registerChromeUrl()` in your background script. Example taken from the QuickFolders add-on:

```
messenger.BootstrapLoader.registerChromeUrl([ 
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

### BootstrapLoader.registerBootstrapScript()

Register your bootstrap script via a call to:

```
  messenger.BootstrapLoader.registerBootstrapScript("bootstrap.js")
```