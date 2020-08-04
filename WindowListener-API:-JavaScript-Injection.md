The WindowListener API will load the registered JavaScript file into the given window and it will have access to all core Thunderbird APIs, the same as it was possible for legacy extensions. The WindowListener API expects that these JavaScript files implement at least the following two functions:
* `onLoad(activatedWhileWindowOpen)`
* `onUnload(deactivatedWhileWindowOpen)`

The `onLoad` function is called when the add-on should load its content into the window. The parameter `activatedWhileWindowOpen` indicates whether the load request is caused by the window being opened or by the add-on being activated while the window is already open.

The `onUnload` function is called when the add-on should unload its content from the window. The parameter `deactivatedWhileWindowOpen` indicates whether the unload request is caused by the window being closed or by the add-on being deactivated, while the window is still open (which requires removal of all UI modifications).

The following example is once more derived from the QuickFolders add-on:
```
// Import any needed modules.
var { Services } = ChromeUtils.import("resource://gre/modules/Services.jsm");

// Load an additional JavaScript file.
Services.scriptloader.loadSubScript("chrome://quickfolders/content/quickfolders.js", window, "UTF-8");

// Conditionally load a JavaScript file for the windows platform
if (Services.appinfo.OS == "WINNT") {
  Services.scriptloader.loadSubScript("chrome://quickfolders/content/quickfolders_windows.js", window, "UTF-8");
}

function onLoad(activatedWhileWindowOpen) {
  ...
}

function onUnload(deactivatedWhileWindowOpen) {
  // Cleaning up the window UI is only needed when the
  // add-on is being deactivated/removed while the window
  // is still open. It can be skipped otherwise.
  if (!deactivatedWhileWindowOpen) {
    return
  }
  ...
}
```

You do not need to define any event listeners to trigger function calls after the window has been loaded or unloaded, simply place your calls in `onLoad` and/or `onUnload`.

## The Add-on Scope

The WindowListener API is _not_ loading the registered script directly into the global window scope of the opened window, but into a unique wrapper object to prevent naming collisions between different add-ons. This effectively creates a protected scope for your add-on.

The following global objects are available in your add-on scope:

* `window`: A reference to the parent `window` object of the opened window.
* `document`: An alias for `window.document`.
* `WL`: An object which holds a few helper objects and functions:
   * `extension`: The `extension` object of your add-on. It is partially covered in the [MailExtension API documentation](https://thunderbird-webextensions.readthedocs.io/en/latest/how-to/experiments.html#using-folder-and-message-types) and provides access to a lot of helpful methods to interact with MailExtension APIs, such as `messageManager`, `folderManager`, `windowManager`, `tabManager` and `localeData`. You probably do not need it in your first conversion step.
  * `messenger`: A reference to the main MailExtension/WebExtension object. In Firefox this is called `browser` and in Google Chrome it is called `chrome`. It provides access to the [MailExtension/WebExtension APIs](https://thunderbird-webextensions.readthedocs.io/en/latest/index.html), like `messenger.storage.*`. You probably do not need it in your first conversion step.
  * `injectCSS(path)`: Inject a CSS file into the window. The CSS will be removed automatically on window unload. The function will inject (and return a reference to) a `<html:link rel="stylesheet" href="..." />` object.
  * `injectElements(xulString, arrayOfDtdFiles)`: Inject a XUL fragment generated from the provided XUL string containing one or more XUL elements into the window. The position attributes `insertbefore` and `insertafter` are supported. All added elements will be removed automatically on window unload.

## Loading Additional JavaScript Files

Use `Services.scriptloader.loadSubScript` to load additional JavaScript files. Any file-scope code in each of the loaded scripts will be executed immediately and any object defined in one of the loaded JavaScript files will be available to JavaScript files loaded later.

The registered JavaScript file will be loaded and executed just before its `onLoad` function is being called, so it does not really matter if you have dedicated init functions which you call in `onLoad`, or if initialization occurs by file-scope code of additionally loaded JavaScript files.

There are two different concepts for loading additional Javascript files:

**Load your JavaScript into the `window` object:**
```
  Services.scriptloader.loadSubScript("chrome://path/file.js", window, "UTF-8");
```
This will load your JavaScript code into the global window object, like it was done by the legacy overlay loader of Thunderbird 68. You must make sure to encapsulate all your code into a custom object, do not add all your functions and members directly to the window scope. Most add-ons already obey this rule. By loading your JavaScript directly into the window scope, you probably do not have to adjust your XUL or your JavaScript code to get it running using the WindowListener API.

However, you will not be able to access your loaded JavaScript directly from withing the `onLoad` and `onUnload` functions, as the registered JavaScript file is running inside your protected add-on scope. To access your functions loaded into the window scope, you need to prepend `window.` to your function calls in `onLoad` and `onUnload`.

_You are not allowed to add the `WL` object directly to the window scope. This will be checked for during review. The `WL` object allows access to your local storage and other sensitive information that should not be made available to other add-ons by injecting it into the window scope._

**Load your JavaScript into your protected add-on scope:**
```
  Services.scriptloader.loadSubScript("chrome://path/file.js", this, "UTF-8");
```
This isolates your loaded JavaScript inside your protected add-on scope and it can be accessed from within the `onLoad` and `onUnload` functions. Your JavaScript will _not_ be directly reachable from the global window scope, e.g from `on*` handlers from your injected XUL elements. You would need to change your code and provide the full function signature to your protected scope by prepending `window[WL.scopeName].` to your function calls. Since your code is not running in the global window scope, you also do not have direct access to standard functions like `btoa()`. You can access those by specifying the window scope, e.g. `window.btoa()`.


## onLoad

In `onLoad` you can inject your XUL content and load CSS files.

To add XUL elements to the window, use the `injectElements` helper function available to your add-on scope as shown in the example below. Its first parameter is the XUL string, the second parameter is an array of DTD locale files, which should be used when parsing the XUL string. You should be able to reuse your current XUL without changes while still working with Thunderbird 68.

To add CSS files to the window, use the `injectCSS` helper function available from the global `WL` object in your add-on scope as shown in the following example which is taken from the QuickFolders add-on (using the inject-into-global-window-object concept):

```
function onLoad(isAddonActivation) {
    // Inject a XUL fragment (providing the needed DTD files as well)
    // using the injectElements helper function. The added elements
    // will be automatically removed on window unload.
    WL.injectElements(`
<menuitem id="context-quickFoldersIcon"
    label="&qf.foldercontextmenu.quickfolders.customizeIcon;"
    tag="qfIconAdd"
    class="menuitem-iconic"
    insertafter="folderPaneContext-properties"
    oncommand="QuickFolders.onSelectIcon();"/>
<menuitem id="context-quickFoldersRemoveIcon"
    label="&qf.foldercontextmenu.quickfolders.removeIcon;"
    tag="qfIconRemove"
    class="menuitem-iconic"
    insertafter="context-quickFoldersIcon"
    oncommand="QuickFolders.onRemoveIcon();"/>
`, ["chrome://quickfolders/locale/overlay.dtd"]);

    // Add a CSS file using the injectCSS helper function. The added CSS
    // will be automatically removed on window unload.
    WL.injectCSS("chrome://quickfolders/content/style.css");

    // Call a function provided a JavaScript file loaded into the
    // global window object.
    window.QuickFolders.init();
}
```
## onUnload

All added UI elements have to be removed, when `onUnload` is called. Elements added via the helper functions `injectCSS` and `injectElements` will be removed automatically. You can use `onUnload` also for any other cleanup, e.g. removing observers.