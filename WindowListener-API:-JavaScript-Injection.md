The WindowListener API will load the registered JavaScript file into the given window and it will be executed in the old "legacy" privileged scope. The WindowListener API expects that these JavaScript files implement at least the following two functions:
* `onLoad`
* `onUnload`

The `onLoad` function is called when the window is loaded (or the add-on is being activated while the window is already open, e.g. the main messenger window). The `onUnload` functionis called when the window is unloaded (or while the add-on is being deactivated, while the window is still open).

The WindowListener API is *not* loading the registered scripts directly into the window object of the opened window, but into a unique wrapper object to prevent scope collisions between different add-ons. The name of the injected wrapper object is passed to the `onLoad` and `onUnload` functions in the `namespace` parameter.

```
// import Services as an example
var { Services } = ChromeUtils.import("resource://gre/modules/Services.jsm");

// called on window load or on add-on activation while window is already open
function onLoad(wasAlreadyOpen, namespace) {
  ...
}

// called on window unload or on add-on deactivation while window is still open
function onUnload(isAddOnShutDown, namespace) {
  ...
}
```

You can define more custom functions in this file. You do not need to define any event listeners to trigger function calls after the window has been loaded or unloaded, simply place your calls in `onLoad()` and/or `onUnload()`.

## onLoad()

In `onLoad()` you can load all other needed JavaScript files and inject the XUL content. You need to chunk your XUL into grouped pieces and manually add those pieces to the document using the built-in `window.MozXULElement.parseXULToFragment()` function as seen in the example below. Its first parameter is the XUL string, the second parameter is an array of DTD locale files, which should be used when parsing the XUL string. You should be able to reuse your current XUL without changes while still working with Thunderbird 68.

To load a CSS files, add a `<html:link rel="stylesheet" href="...">` element to `window.document.documentElement` as shown in the example below.

Consequences of being loaded into a wrapper object and not into the global window:

* Any element added to the window is living in the top window object, so any `on*` handler needs to include the full hierarchy (see the `oncommand` handler in the example below)

```
function onLoad(wasAlreadyOpen, namespace) { 
    // Load all JS directly
    // This a 1-to-1 replacement for the script tags in the former overlay files,
    // so keep the same order if multiple files are loaded.
    Services.scriptloader.loadSubScript("chrome://quickfolders/content/quickfolders.js", this, "UTF-8");

    // append to MailToolbarPalette
    let toolbarpalette = window.MozXULElement.parseXULToFragment(`
        <toolbarbutton id="QuickFolders-skipfolder"
            class="${namespace} toolbarbutton-1 chromeclass-toolbar-additional"
            label="&quickfolders.toolbar.skip;" 
            tooltiptext="&qf.tooltip.skipUnreadFolder;" 
            oncommand="${namespace}.QuickFolders.Interface.onSkipFolder(null);"
        />
`, 
    ["chrome://quickfolders/locale/overlay.dtd"]);
    // Add the parsed fragment to the UI.
    window.document.getElementById("MailToolbarPalette").appendChild(toolbarpalette);

    // add CSS
    let styles = window.MozXULElement.parseXULToFragment(`	
    <html:link class="${namespace}" rel="stylesheet" href="chrome://quickfolders/content/style.css" />);
    // Add the parsed fragment to the UI.
    window.document.documentElement.appendChild(styles);
}
```

## onUnload()

You should either keep track of the `ids` of added elements or attach a unique `class` to all added elements, as you must clean up after yourself: You have to remove all added elements when `onUnload()` is called.

The above example is simply adding its unique namespace to the `class` attribute of all added elements. In `onUnload()` it can remove all of them:

```
function onUnload(isAddOnShutDown, namespace) {
    // no need to clean up UI on global shutdown
    if (isAddOnShutDown)
        return;

    // Remove all our added elements which are tagged with a unique classname
    let elements = Array.from(window.document.getElementsByClassName(namespace));
    console.log(elements);
    for (let element of elements) {
        element.remove();
    }
}
```