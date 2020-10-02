This tutorial includes the following steps:
* convert your `DTD` and `properties` locale files to the new WebExtension i18n JSON format
* update add-on to only use new WebExtension i18n locale files

## Convert legacy locale files to the new WebExtension i18n JSON format

We have created a tool for the actual file conversion. You can download it from the [addon-developer-support repository](https://github.com/thundernest/addon-developer-support/tree/master/tools/locale-converter), where you will also find detailed usage instructions.

If it does not exist already, create a `_locales` folder in the root of your add-on source (where the `manifest.json` file is stored). Start the conversion by executing the following command:

```
py locale-converter.py <path/to/legacy-locale-folder> <path/to/_locales-folder>
```

This will merge any string defined in your legacy `DTD` and `properties` locale files into the i18n locale files stored in your `_locales` folder (or creates new ones, if they do not exist yet).

## Replace usage of `DTD` files in XUL snippets injected by the WindowListener API

The `injectElements` function of the WindowListener API supports DTD files as follows:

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

The DTD file parameter can be removed, and the XUL snippet can be updated directly:

```
WL.injectElements(`
<menuitem id="context-quicktextIcon"
    label="&_qf.foldercontextmenu.quicktext.customizeIcon;"
    tag="qfIconAdd"
    class="menuitem-iconic"
    insertafter="folderPaneContext-properties"
    oncommand="Quicktext.onSelectIcon();"/>`.replaceAll(/&_(.*?);/g, i18n));

function i18n(entity) {
    let msg = entity.slice(2,-1);
    return WL.extension.localeData(msg)
}
```

To differentiate standard HTML entities from locale entities (as we only want to replace those), an underscore was added to their names. The entire XUL snippet is applied to a call to `replaceAll`, which

Convert legacy locale files to the new WebExtension i18n JSON format
