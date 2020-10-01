This tutorial includes the following steps:
* migrate your own add-on settings into the local storage of your WebExtension
* update all functions accessing your stored settings to interact with the local storage of your WebExtension

This tutorial will not completely eliminate the usage of the `nsIPrefBranch` interface, as you could still be using some internal Thunderbird preferences. Please inform us about any internal preferences you need access to, so we can discuss making those available via MailExtension APIs.

This tutorial also shows how to load and save preferences in option pages, similar to the methods provided by the formerly used `preferencesBindings.js` script. Additionally it is shown, how to allow your users to import/export their add-on preferences from/to a local file.

**Note:** _This tutorial does not cover the migration from a XUL/XHTML options page to a WebExtension HTML options page. This will be done in a later tutorial._

## Updating manifest.json

Copy the LegacyPrefs API files ([`schema.json`](https://raw.githubusercontent.com/thundernest/addon-developer-support/master/auxiliary-apis/LegacyPrefs/schema.json) and [`implementation.js`](https://raw.githubusercontent.com/thundernest/addon-developer-support/master/auxiliary-apis/LegacyPrefs/implementation.js)) from the addon-developer-support repository into your add-on and define their locations by adding an entry to your `experiment_apis` section of your `manifest.json` file:

```
  "experiment_apis": {
    "LegacyPrefs": {
      "schema": "api/LegacyPrefs/schema.json",
      "parent": {
        "scopes": ["addon_parent"],
        "paths": [["LegacyPrefs"]],
        "script": "api/LegacyPrefs/implementation.js"
      }
    }
  }
```

Also copy the [`preferences.js`](https://raw.githubusercontent.com/thundernest/addon-developer-support/master/scripts/preferences/preferences.js) script from the addon-developer-support repository into your extension and add it to the scripts imported into your background page:

```
"background": {
    "scripts": [
      "scripts/preferences.js",
      "background.js"
    ]
  }
```

The LegacyPrefs API allows you to migrate your settings and after some time you can remove it from your add-on again, together with the migration code. The `preferences.js` script is a convenient wrapper to access the WebExtension local storage. You can find further information in the [addon-developer-support repository](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences), but its functionality will get introduced in this tutorial as well.

## Updating background.js

Interaction with the local storage is of asynchronous nature, so make sure your background script runs inside an asynchronous wrapper. You can use a self calling anonymous asynchronous function:

```
(async () => {

 ...

})()
```

or this old school variant:

```
async function main() {

  ...

}

main()
```
Whenever this tutorial asks to add something to your background script, add it inside your asynchronous wrapper.

Add a default preferences object to your background script. This replaces any other method you currently use to define default preferences. The following example includes additional code explained below and is taken from the Quicktext add-on:

```
  // Define default prefs.
  let defaultPrefs = {
      "counter": 0,
      "settingsFolder": "",
      "defaultImport": "",
      "menuCollapse": true,
      "toolbar": true,
      "popup": false,
      "keywordKey": "Tab",
      "shortcutModifier": "alt",
      "shortcutTypeAdv": false,
      "collapseState": ""
  };
  await preferences.init(defaultPrefs);

  // Legacy pref migration using the LegacyPrefs API.
  const legacyPrefBranch = "extensions.quicktext.";
  const prefNames = Object.keys(defaultPrefs);
  for (let prefName of prefNames) {
    let legacyValue = await messenger.LegacyPrefs.getUserPref(`${legacyPrefBranch}${prefName}`);
    if (legacyValue !== null) {
      console.log(`Migrating legacy preference <${legacyPrefBranch}${prefName}> = <${legacyValue}>.`);
      preferences.setPref(prefName, legacyValue);

      // Clear the legacy value.
      messenger.LegacyPrefs.clearUserPref(`${legacyPrefBranch}${prefName}`);
    }
  }
```

To simplify this step, do not change the name of your preferences. You may cut out the parent branch name, so `extensions.quicktext.counter` becomes just `counter`.

The call to `await preferences.init(defaultPrefs)` (from the loaded `preferences.js` script) will initialize the preference system in your background page and sets the default values.

After the preferences have been initialized, we migrate any existing legacy preference using the LegacyPrefs API. For simplicity, we use the defined default preferences object and check each of the defined keys for a user defined legacy value and update the new preference system using `preferences.setPref()`. To make sure the migration code runs only once, the user defined legacy value has to be cleared.

In your background script you can now access your preferences using `preferences.setPref(<name>,<value>)` and `preferences.getPref(<name>, <fallback>)`. If you try to get a preference, which does not exist and does not have a default value, the provided fallback value will be returned (or `null`).

**Note:** _Even though the local storage is of asynchronous nature, the `setPref` and `getPref` functions do not need to be awaited for, they are synchronous. As many add-ons are still using the synchronous concept, it may be a bit of work to adapt the code to a state, where asynchronous calls can be placed whenever preferences need to be accessed. The provided `preferences.js` script therefore uses a buffer object to hold copies of the preferences, which can be accessed synchronously. If a preference is updated, all instances of this script will get notified and update their local buffer object asynchronously in the background. To avoid issues, you should access the preferences in your local storage only by the provided `preferences.js` script. At a later point, when the add-on has moved forward to be fully asynchronous, you may replace the provided `preferences.js` script by another one, which is accessing the local storage directly._

## Using `preference.js` in WebExtension pages

To access the preferences in other WebExtension areas (HTML pages) of your add-on, like `browser_action` popups, option pages or windows created with the windows API, you have to load the `preferences.js` script using a `script` tag inside the head tag of your HTML page:

```
<script src="scripts/preferences.js" type="application/javascript"></script>
```

You also have to initialize the preferences by calling `await preferences.init()` in the `load` event of your window. The things you do on load need to be adjusted a bit: **You need to use an asynchronous load function!** This makes sure the preferences have been initialized before they are used. A simple example could look like so:

```
window.addEventListener("load", onload);

async function onload() {
 await preferences.init();
 ...
 <other function calls needed during load>
 ...
}
```

Note that there is no default preference object passed to `preferences.init()`. This will load the already defined default preferences, instead of replacing them.

## Using `preferences.js` in legacy code injected by the WindowListener API

Accessing the new preferences from legacy code is not much different to accessing them from WebExtension pages. You need to include the `preferences.js` script using `Services.scriptloader.loadSubScript()`. One difference is, that `messenger.storage.*`, which the `preferences.js` script is using to access the local storage, is not directly available in legacy code. The WindowListener API is providing that part of its `WL` object, which is available to file scope code of all registered injector scripts ([see here for details](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-JavaScript-Injection#the-add-on-scope)).

This works inside an asynchronous `onLoad` function of any registered injector script:

```
let aObj = {};
Services.scriptloader.loadSubScript("chrome://path/to/preferences.js", aObj , "UTF-8");
aObj.messenger = WL.messenger;
await aObj.preferences.init();
aObj.preferences.getPref(<prefName>);
```

The `aObj` is just a placeholder/example here and you have to check your code, what is the best place to load the `preferences.js` script into. If your add-on is already loading all of its JavaScript into a dedicated object (which is generally a good idea), the content of an asynchronous `onLoad` function could look like this:

```
// The addonCode.js script creates an object "gAddon" which holds all the
// needed JavaScript and loads that into the global window object.
Services.scriptloader.loadSubScript("chrome://path/to/addonCode.js", window, "UTF-8");

// The addonCode.js script could already load the preferences.js script into
// gAddon by itself, if not, do it here.
Services.scriptloader.loadSubScript("chrome://path/to/preferences.js", window.gAddon, "UTF-8");

// Add the messenger object.
window.gAddon.messenger = WL.messenger;

await window.gAddon.preferences.init()
```

Now you can use `gAddon.preferences.getPref` and `gAddon.preferences.setPref` wherever you need to access your preferences.

## Using `preferences.js` in legacy code inside a JSM

If your add-on is already utilizing a JSM to load all your add-on code, you do not have to load and init the preferences with each new window, but only once. The best place for that is during add-on startup. Users of the WindowLister API can use `messenger.WindowListener.registerStartupScript` to register a startup script to initialize the preference before anything else is being executed. Users of the BoostrapLoader API can do that inside their bootstrap.js. The following example is taken from the startup script of the Quicktext add-on:

```
var { gQuicktext } = ChromeUtils.import("chrome://quicktext/content/modules/wzQuicktext.jsm");

async function startup() {
    // inject WebExtension messenger object into JSM
    gQuicktext.messenger = WL.messenger;

    // Load preferences asynchronously from WebExtension storage into a local
    // obj into the global JSM. We could do this in onLoad() for every window
    // we are opening, or once for a global JSM.
    await gQuicktext.preferences.init();
}
```

Quicktext simply has to import its main JSM file into each window (which it is doing already) and can use `gQuicktext.preferences.setPref` and `gQuicktext.preferences.getPref` to access its preferences.

## Load and save preferences in option pages

The `preference.js` script provides similar features as the formerly used `preferencesBindings.js` script. If your options page contains XUL elements with `preference` attributes, you can call `preferences.loadPreferences(window)` to load the appropriate preference values into these elements. Please account for the following differences:
* No need to register preference types using `Preferences.addAll` or similar methods. The preference type is taken from the default value definition.
* An element will instantly update the linked preference, after its value has been changed by the user. Add the `instantApply` attribute to the element and set it to `false` to prevent that.
* If a preference is modified elsewhere, the value of all linked elements will be automatically updated to the new value.

If the instant update of preference values has been disabled, manually call `preferences.savePreferences()` to update all preferences with the current value of their linked elements.

## Importing and exporting preferences

You could add methods to import and export your add-on preferences to the add-on options page, or any other WebExtenion page of your add-on. All you need is an `<input type="button">` element to trigger the export and an `<input type="file">` element to trigger the import.

```
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8"/>
    </head>
    <body>
        <input id="exportButton" type="button" value="Export"></button>
        <input id="importFile" type="file" accept="application/json" ></td>
        <script src="options.js"></script>
    </body>
</html>
```
In the associated `options.js`, you can react to user events:

```
async function exportStorage(){
  let storage = await messenger.storage.local.get();
  let blob = new Blob([JSON.stringify(storage)], {type : 'application/json'});
 
  return browser.downloads.download({
    url: window.URL.createObjectURL(blob),
    saveAs: true,
    filename: 'preferences.json'
  });
}

async function importStorage() {
  const reader = new FileReader();

  reader.onload = async (e) => {
    let storage;
    try {
      storage = JSON.parse(e.target.result);
    } catch(e){
      console.log("Import failed");
      return false;
    }
    // Do something with the loaded storage.
        await messenger.storage.local.set(storage);   
  };

  reader.readAsText(this.files[0]);
}

document.getElementById('exportButton').addEventListener('click', exportStorage);
document.getElementById("importFile").addEventListener("change", importStorage);
```
