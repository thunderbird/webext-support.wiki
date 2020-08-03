The WindowListener API will load the registered JavaScript file into the given window and it will be executed in the old "legacy" privileged scope. The WindowListener API expects that these JavaScript files implement at least the following two functions:
* `onLoad(activatedWhileWindowOpen)`
* `onUnload(deactivatedWhileWindowOpen)`

The `onLoad` function is called when the add-on should load its content into the window. The parameter `activatedWhileWindowOpen` indicates wether the load request is caused by the window being opened or by the add-on being activated while the window is already open.

The `onUnload` function is called when the add-on should unload its content from the window. The parameter `deactivatedWhileWindowOpen` indicates wether the unload request is caused by the window being closed or by the add-on being deactivated, while the window is still open (which requires removal of all UI modifications).

The following example is once more derived from the QuickFolders add-on:
```
// Import any needed modules.
var { Services } = ChromeUtils.import("resource://gre/modules/Services.jsm");

// Load an additional JavaScript file.
Services.scriptloader.loadSubScript("chrome://quickfolders/content/quickfolders.js", this, "UTF-8");

// Conditionally load a JavaScript file for the windows plattform
if (Services.appinfo.OS == "WINNT") {
  Services.scriptloader.loadSubScript("chrome://quickfolders/content/quickfolders_windows.js", this, "UTF-8");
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

You can define more custom functions in this file. You do not need to define any event listeners to trigger function calls after the window has been loaded or unloaded, simply place your calls in `onLoad` and/or `onUnload`.

## The Add-on Scope

**Note:** _We are currently evaluating a different injection concept as described in this [issue](https://github.com/thundernest/addon-developer-support/issues/8#issuecomment-667636100), which is not using the namespace introduced below. The guide has not been updated yet, but it appears the approach explained in the issue requires less changes to your XUL and JavaScript sources._

The WindowListener API is _not_ loading the registered script directly into the global window scope of the opened window, but into a unique wrapper object to prevent naming collisions between different add-ons. This effectively creates a protected scope for your add-on.

The following global objects are available in your add-on scope:

* `window`: A reference to the parent `window` object of the opened window.
* `document`: An alias for `window.document`.
* `extension`: The `extension` object of your add-on. It is partially covered in the [MailExtension API documentation](https://thunderbird-webextensions.readthedocs.io/en/latest/how-to/experiments.html#using-folder-and-message-types) and provides access to a lot of helpful methods to interact with MailExtension APIs, such as `messageManager`, `folderManager`, `windowManager`, `tabManager` and `localeData`. You probably do not need it in your first conversion step.
* `messenger`: A reference to the main MailExtension/WebExtension object. In Firefox this is called `browser` and in Google Chrome it is called `chrome`. It provides access to the [MailExtension/WebExtension APIs](https://thunderbird-webextensions.readthedocs.io/en/latest/index.html), like `messenger.storage.*`. You probably do not need it in your first conversion step.
* `namespace`: The unique name of the wrapper object your script is being loaded into. If a call to any of your functions originates from the global window scope, like `on*` handlers in your XUL fragments or callbacks and similar function calls, these calls need to have the full function signature, which includes the name of the injected wrapper object: `window[namespace].*` (see the `oncommand` handler in the example below).

The following helper functions are available in your add-on scope:

* `injectCSS(path)`: Inject a CSS file into the window. The CSS will be removed automatically on window unload. The function will inject (and return a reference to) a `<html:link rel="stylesheet" href="..." />` object.
* `injectElements(xulString, arrayOfDtdFiles)`: Inject a XUL fragment generated from the provided XUL string containing one or more XUL elements into the window. The position attributes `insertbefore` and `insertafter` are supported. All added elements will be removed automatically on window unload. 

## Loading Additional JavaScript Files

Use `Services.scriptloader.loadSubScript` to load additional JavaScript files into your add-on scope. Any file-scope code in each of the loaded scripts will be executed immediately and any object defined in one of the loaded JavaScript files will be available to JavaScript files loaded later. All loaded JavaScript files will have access to the global objects defined above.

The injected JavaScript file will be loaded and executed just before its `onLoad` function is being called, so it does not really matter if you have dedicated init functions which you call in `onLoad`, or if initialization occurs by file-scope code executed during load of the JavaScript file.

**Note:** _If your script throws errors that some standard function call is not defined, you probably just have to prefix the function call with `window.`, as your script is not executed in the window scope._

## onLoad

In `onLoad` you can inject your XUL content and load CSS files. 

To add XUL elements to the window, use the `injectElements` helper function available to your add-on scope as shown in the example below. Its first parameter is the XUL string, the second parameter is an array of DTD locale files, which should be used when parsing the XUL string. You should be able to reuse your current XUL without changes while still working with Thunderbird 68.

To add CSS files to the window, use the `injectCSS` helper function available to your add-on scope as shown in the following example which is taken from the QuickFolders add-on:

```
function onLoad(isAddonActivation) { 
    // Inject a XUL fragment (providing the needed DTD files as well)
    // using the injectElements helper function. The added elements
    // will be automatically removed on window unload.
    injectElements(`
<toolbarpalette id="MailToolbarPalette">
    <toolbarbutton id="QuickFolders-toolbar-button" 
      class="toolbarbutton-1 chromeclass-toolbar-additional"
      label="&qf.toolbar.quickfolders.toolbar;" 
      tooltiptext="&qf.toolbar.quickfolders.toolbar;"
      oncommand="window.${namespace}.QuickFolders.toggleToolbar();"
      checked="true"
      />
    <toolbarbutton id="QuickFolders-createfolder" 
      class="toolbarbutton-1 chromeclass-toolbar-additional"
      label="&quickfolders.toolbar.newsubfolder;" 
      tooltiptext="&quickfolders.toolbar.newsubfolder;" 
      oncommand="window.${namespace}.QuickFolders.onCreateInstantFolder();"
      />
    <toolbarbutton id="QuickFolders-skipfolder"
      class="toolbarbutton-1 chromeclass-toolbar-additional"
      label="&quickfolders.toolbar.skip;" 
      tooltiptext="&qf.tooltip.skipUnreadFolder;" 
      oncommand="window.${namespace}.QuickFolders.onSkipFolder();"
      />
</toolbarpalette>
<menuitem id="context-quickFoldersIcon"
    label="&qf.foldercontextmenu.quickfolders.customizeIcon;"
    tag="qfIconAdd"
    class="menuitem-iconic"
    insertafter="folderPaneContext-properties"
    oncommand="window.${namespace}.QuickFolders.onSelectIcon();"/>
<menuitem id="context-quickFoldersRemoveIcon"
    label="&qf.foldercontextmenu.quickfolders.removeIcon;"
    tag="qfIconRemove"
    class="menuitem-iconic"
    insertafter="context-quickFoldersIcon"
    oncommand="window.${namespace}.QuickFolders.onRemoveIcon();"/>
`, ["chrome://quickfolders/locale/overlay.dtd"]);

    // Add a CSS file using the injectCSS helper function. The added CSS
    // will be automatically removed on window unload.
    injectCSS("chrome://quickfolders/content/style.css");

    // Call a function provided by the loaded JavaScript file.
    QuickFolders.init();
}
```
## onUnload

All added UI elements have to be removed, when `onUnload` is called. Elements added via the helper functions `injectCSS` and `injectElements` will be removed automatically. You can use `onUnload` also for any other cleanup, e.g. removing observers.