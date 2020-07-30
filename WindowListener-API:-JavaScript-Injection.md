The WindowListener API will load the registered JavaScript file into the given window and it will be executed in the old "legacy" privileged scope. The WindowListener API expects that these JavaScript files implement at least the following two functions:
* `onLoad(isAddonActivationWhileWindowIsOpen)`
* `onUnload(isAddonDeactivationWhileWindowIsOpen)`

The `onLoad` function is called when the add-on should load its content into the window. The parameter `isAddonActivationWhileWindowIsOpen` indicates wether the load request is caused by the window being opened or by the add-on being activated while the window is already open, e.g. the main messenger window.

The `onUnload` function is called when the add-on should unload its content from the window. The parameter `isAddonDeactivationWhileWindowIsOpen` indicates wether the unload request is caused by the window being closed or by the add-on being deactivated, while the window is still open (which requires removal of all UI modifications).

The following example is once more derived from the QuickFolders add-on:
```
// Import any needed modules.
var { Services } = ChromeUtils.import("resource://gre/modules/Services.jsm");

// Load an additional JavaScript file.
Services.scriptloader.loadSubScript("chrome://quickfolders/content/quickfolders.js", this, "UTF-8");
// Conditionally load a script for the windows plattform
if (Services.appinfo.OS == "WINNT") {
  Services.scriptloader.loadSubScript("chrome://quickfolders/content/quickfolders_windows.js", this, "UTF-8");
}

function onLoad(isAddonActivationWhileWindowIsOpen) {
  ...
}

function onUnload(isAddonDeactivationWhileWindowIsOpen) {
  // Cleaning up the window UI is only needed when the
  // add-on is being deactivated/removed while the window
  // is still open. It can be skipped otherwise.
  if (!isAddonDeactivationWhileWindowIsOpen) {
    return
  }
  ...
}
```

You can define more custom functions in this file. You do not need to define any event listeners to trigger function calls after the window has been loaded or unloaded, simply place your calls in `onLoad` and/or `onUnload`.

## Scope and loading of other JavaScript files 

The WindowListener API is _not_ loading the registered script directly into the global window scope of the opened window, but into a unique wrapper object to prevent naming collisions between different add-ons. This effectively creates a protected scope for your add-on. The following global objects are available in that scope:

* `window`: A reference to the parent `window` object of the opened window.
* `document`: An alias for `window.document`.
* `extension`: The `extension` object of your add-on. It is partially covered in the [MailExtension API documentation](https://thunderbird-webextensions.readthedocs.io/en/latest/how-to/experiments.html#using-folder-and-message-types) and provides access to a lot of helpful methods to interact with MailExtension APIs, such as `messageManager`, `folderManager`, `windowManager`, `tabManager` and `localeData`. You probably do not need it in your first conversion step.
* `messenger`: A reference to the main MailExtension/WebExtension object. In Firefox this is called `browser` and in Google Chrome it is called `chrome`. It provides access to the [MailExtension/WebExtension APIs](https://thunderbird-webextensions.readthedocs.io/en/latest/index.html), like `messenger.storage.*`. You probably do not need it in your first conversion step.
* `namespace`: The unique name of the wrapper object your script is being loaded into. If a call to any of your functions originates from the global window scope, like `on*` handlers in your XUL fragments or callbacks and similar function calls, these calls need to have the full function signature, which includes the name of the injected wrapper object: `window[namespace].*` (see the `oncommand` handler in the example below).

Using `Services.scriptloader.loadSubScript` allows to load additional JavaScript files into your scope. Any file-scope code in each of the loaded scripts will be executed immediately and any object defined in one of the loaded JavaScript files will be available to JavaScript files loaded later. All loaded JavaScript files will have access to the global objects defined above.

The injected JavaScript file will be loaded and executed just before its `onLoad` function is being called, so it does not really matter if you have dedicated init functions which you call in `onLoad`, or if initialization occurs by file-scope code executed during load.

**Note:** _If your script throws errors that some standard function call is not defined, you probably just have to prefix the function call with `window.`, as your script is not executed in the window scope._

## onLoad

In `onLoad` you can inject your XUL content and load CSS files. 

You need to chunk your XUL into grouped pieces and manually add those pieces to the document using the built-in `window.MozXULElement.parseXULToFragment()` function as seen in the example below. Its first parameter is the XUL string, the second parameter is an array of DTD locale files, which should be used when parsing the XUL string. You should be able to reuse your current XUL without changes while still working with Thunderbird 68.

To load a CSS files, add a `<html:link rel="stylesheet" href="...">` element to `window.document.documentElement` as shown in following example which is taken from the QuickFolders add-on:

```
function onLoad(isAddonActivation) { 
    // Load a XUL fragment (providing the needed DTD files as well)
    let toolbarbutton = window.MozXULElement.parseXULToFragment(`
        <toolbarbutton id="QuickFolders-skipfolder"
            class="${namespace} toolbarbutton-1 chromeclass-toolbar-additional"
            label="&quickfolders.toolbar.skip;" 
            tooltiptext="&qf.tooltip.skipUnreadFolder;" 
            oncommand="window.${namespace}.QuickFolders.Interface.onSkipFolder(null);"
        />`,
        ["chrome://quickfolders/locale/overlay.dtd"]);
    // Add the loaded XUL fragment to the document
    window.document.getElementById("MailToolbarPalette").appendChild(toolbarbutton);

    // Load a CSS file.
    let styles = window.MozXULElement.parseXULToFragment(`	
        <html:link class="${namespace}" rel="stylesheet" href="chrome://quickfolders/content/style1.css" />
        <html:link class="${namespace}" rel="stylesheet" href="chrome://quickfolders/content/style2.css" />`);
    // Add the loaded CSS file to the document.
    window.document.documentElement.appendChild(styles);

    // Call a function provided by the loaded JavaScript file.
    QuickFolders.init();
}
```
**Note:** _We are currently evaluating, why the `<html:link />` does not work in TB68. It does work in TB78, where we actually want to use this._

## onUnload

You should either keep track of the `ids` of added elements or attach a unique `class` to all added elements, as you must clean up after yourself: You have to remove all added elements when `onUnload` is called.

The above example is simply adding the unique namespace of this injeced object as an additional class to all added elements. In `onUnload` it can remove all of them:

```
function onUnload(isAddonDeactivationWhileWindowIsOpen) {
    // The add-on must unload its content (UI) from the window, if the add-on is being deactivated.
    // This can be skipped if the window is being closed, either by the user or because Thunderbird
    // itself is shut down.
    if (!isAddonDeactivationWhileWindowIsOpen)
      return;

    // Remove all our added elements which are tagged with a unique classname
    let elements = Array.from(window.document.getElementsByClassName(namespace));
    for (let element of elements) {
        element.remove();
    }
}
```