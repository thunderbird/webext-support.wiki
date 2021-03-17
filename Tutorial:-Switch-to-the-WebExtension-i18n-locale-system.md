This tutorial includes the following steps:
* convert your `DTD` and `properties` locale files to the new WebExtension i18n JSON format using a converter tool
* remove usage of `DTD` files
* remove usage of `nsIStringBundle` and `properties` files

This tutorial also shows, how to automatically localize i18n locale strings in WebExtension HTML windows, like option pages, browser action pages or any other page created using the `windows` API.

## Convert legacy locale files to the new WebExtension i18n JSON format

We have created a Python tool for the actual file conversion. You can download it from the [addon-developer-support repository](https://github.com/thundernest/addon-developer-support/tree/master/tools/locale-converter), where you will also find detailed usage instructions, including how to set up a Python environment.

If it does not exist already, create a `_locales` folder in the root of your add-on source (where the `manifest.json` file is stored). Start the conversion by executing the following command:

```
py locale-converter.py <path/to/legacy-locale-folder> <path/to/_locales-folder>
```

This will merge any string defined in your legacy `DTD` and `properties` locale files into the i18n locale files stored in your `_locales` folder (or creates new ones, if they do not exist yet).

**Note:** _If you are not able to set up a Python environment on your system, [send me](mailto:john@thunderbird.net) a link to your add-on and I will convert the files for you._

## Replace usage of `DTD` files in XUL fragments injected by the WindowListener API

The `injectElements()` function of the WindowListener API supports DTD files as follows:

```
WL.injectElements(`
<menuitem id="context-quicktextIcon"
    label="&qf.foldercontextmenu.quicktext.customizeIcon;"
    tag="qfIconAdd"
    class="menuitem-iconic"
    insertafter="folderPaneContext-properties"
    oncommand="Quicktext.onSelectIcon();"/>`,
 ["chrome://quicktext/locale/overlay.dtd"]);
```

After you have converted your legacy locale files to i18n JSON, you can be remove the DTD file parameter and adjust the syntax of the locale string placeholders:

```
WL.injectElements(`
<menuitem id="context-quicktextIcon"
    label="__MSG_qf.foldercontextmenu.quicktext.customizeIcon__"
    tag="qfIconAdd"
    class="menuitem-iconic"
    insertafter="folderPaneContext-properties"
    oncommand="Quicktext.onSelectIcon();"/>`);
```

Replace your legacy locale entities by standard i18n locale strings, which look like `__MSG_<message-name>__` as done in the example shown above. The `WL.injectElements` method will replace such i18n locale strings by their i18n values.

**Note:** _The automatic localization feature was added to the [WindowListener API](https://github.com/thundernest/addon-developer-support/tree/master/wrapper-apis/WindowListener) in version 1.23._

## Replace usage of `nsIStringBundle` and `properties` locale files in legacy JavaScript

JavaScript code loaded by the WindowListener or BootstrapLoader API (or any other WebExtension Experiment), has access to the `extension` object. That object provides `extension.localeData.localizeMessage` to lookup i18n locale strings:

```
var { ExtensionParent } = ChromeUtils.import("resource://gre/modules/ExtensionParent.jsm");
let extension = ExtensionParent.GlobalManager.getExtension(<your-add-on-id>);
let localized = extension.localeData.localizeMessage("a_locale_identifier");
```

## Automatically replace i18n locale strings in XUL documents

As shown in a previous section, standard i18n locale strings in XUL fragments which are injected into Thunderbird using the `WL.injectElements` method, are automatically replaced, before the XUL is actually injected. For this to work for XUL documents, which are opened via `window.openDialog` and friends, include the `i18n.js` script provided by the [addon-developer-support-repository](https://github.com/thundernest/addon-developer-support/tree/master/scripts/i18n):

```
Services.scriptloader.loadSubScript("chrome://path/to/i18n.js", this, "UTF-8");
```

and execute `i18n.updateDocument()` in a `DOMContentLoaded` event listener:

```
document.addEventListener('DOMContentLoaded', () => {
  var { ExtensionParent } = ChromeUtils.import("resource://gre/modules/ExtensionParent.jsm");
  let extension = ExtensionParent.GlobalManager.getExtension(<your-add-on-id>);  
  i18n.updateDocument({extension});
}, { once: true });
```

Note the optional parameter to `i18n.updateDocument`, specifying your `extension` object. More details and usage instructions for the `i18n.js` script can be found in the [addon-developer-support-repository](https://github.com/thundernest/addon-developer-support/tree/master/scripts/i18n).

## Automatically replace i18n locale strings in standard WebExtension HTML

To replace standard i18n locale string in HTML WebExtension pages, like option pages or browser action pages, include the `i18n.js` script provided by the [addon-developer-support-repository](https://github.com/thundernest/addon-developer-support/tree/master/scripts/i18n) and execute `i18n.updateDocument()` in a `DOMContentLoaded` event listener:

```
document.addEventListener('DOMContentLoaded', () => {
  i18n.updateDocument();
}, { once: true });
```

More details and usage instructions for the `i18n.js` script can be found in the [addon-developer-support-repository](https://github.com/thundernest/addon-developer-support/tree/master/scripts/i18n).
