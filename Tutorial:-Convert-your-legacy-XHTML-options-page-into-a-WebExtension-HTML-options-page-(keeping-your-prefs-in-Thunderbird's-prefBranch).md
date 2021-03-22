This tutorial is based on a messaging approach. Preferences are no longer accessed directly, but a `getPref` or `setPref` request is sent to the WebExtension background page, which processes the request and returns a value. For these requests it does not matter which storage back-end is actually used, as long as the preference handler loaded into the WebExtension background page is able to successfully process the requests. We currently provide a [legacy prefBranch handler](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences/backgroundHandler) and a [WebExtension local storage handler](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences/backgroundHandler).

After converting multiple add-ons, it became evident, that this approach is the most flexible one:
* Developers can continue to use the prefBranch and do not have to change all preference calls in the add-on just to convert the legacy XHTML options page into a WebExtenions HTML options page (this tutorial).
* Developers can replace direct preference calls in their add-on code step-by-step by messaging requests (wrapped in easy to use `getPref()` and `setPref()` functions).
* Once all preference calls have been replaced by background messaging, developers can replace the prefBranch preference handler by the local storage preference handler to migrate away from the legacy pref system.
* Messaging is future proof and is not affected by fission (a.k.s e10s or electrolysis), which was enabled in Thunderbird 86 Beta.

&nbsp;

## Get the required files from the addon-developer-support repository

Check the following requirements:
 * [WindowListener API](https://github.com/thundernest/addon-developer-support/tree/master/wrapper-apis/WindowListener) (minimum v1.45)
 * [LegacyPrefs API](https://github.com/thundernest/addon-developer-support/tree/master/auxiliary-apis/LegacyPrefs) (minimum v1.7)
 * [preferences.js](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences) (minimum v2.1)
 * [notifyTools.js](https://github.com/thundernest/addon-developer-support/tree/master/scripts/notifyTools) (minimum v1.2)
 * [prefBranchHandler.js](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences/backgroundHandler) (minimum v1.0)

   &nbsp;

## Replace the `preferencesBindings.js` script

The `preferencesBindings.js` script was commonly used to automate loading and saving of preferences in option pages. Replace it by loading the `notifyUtils.js` and `preferences.js` scipts with your legacy XHTML options page and include the prefBranch preference handler in the WebExtensions background page (for example by including the `prefBranchHandler.js` script in the scripts array in the `background` entry of your `manifest.json` file).

To automatically handle loading and saving of all preferences found in the options page, call `preferences.load(window)` during load of your legacy XHTML options page.

If you did not use `preferencesBindings.js` before, you can manually load and save your preferences by using the [`preferences.setPref()`](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences#preferencessetprefaname-avalue) and [`preferences.getPref()`](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences#preferencesgetprefaname-afallback) functions. See [`preferences.initCache()`](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences#async-preferencesinitcache) for synchronous preference access.

Enable the preference handler in your background page by calling [`prefBranchHandler.init(defaults, branch)`](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences/backgroundHandler#async-prefbranchhandlerinitdefaults-branch) and [`prefBranchHandler.enableListeners()`](https://github.com/thundernest/addon-developer-support/tree/master/scripts/preferences/backgroundHandler#async-prefbranchhandlerenablelisteners). Example:

```
prefBranchHandler.init(
  {
    seperator: "\u001A",
    to_address: "",
    disable_global_book: true,
    max_number_of_categories: 100,
  },
  "extensions.sendtocategory."
);
prefBranchHandler.enableListeners();
```

Since preference defaults are now set by `prefBranchHandler.init()`, the `WindowListener.registerDefaultPrefs()` call is obsolete and must be removed.

Example conversion step: [Step 3 of the conversion of the CategoryManager add-on](https://github.com/jobisoft/CategoryManager/pull/68/commits/714081ff8ff9c058fabb6c6d9e7dbfb9f09aa334)

*Progress: Your add-on will work as before. All code which accessed the prefBranch can continue to do so and does not need to be touched. The options page is sending its preference requests to the prefBranch preference handler in the WebExtension background page.*

&nbsp;

## Convert your legacy XHTML page to a WebExtension HTML options page.

This needs to be done by hand. You have to redesign your options dialog using standard HTML/CSS and Javascript. Most XUL input elements can be replaced by [HTML `input` elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Input), like `<input type="text">`. 

To automatically handle loading and saving of all preferences found in the options page, call `preferences.load()` during load of the WebExtension HTML options page as before. The `notifyUtils.js` script is no longer needed.

To register the new options page, add an `options_ui`entry to your `manifest.json` file:

```
  "options_ui": {
    "page": "content/preferences/options.html"
  }
```

If you do not want the options page to be displayed inline inside the add-on manager, you can include the [`open_in_tab`](https://developer.thunderbird.net/add-ons/mailextensions#options-page) property.

You can remove the old XHTML options page and its registration in the WindowListener API (the call to `messenger.WindowListener.registerOptionsPage()`).

Example conversion step: [Step 5 of the conversion of the CategoryManager add-on](https://github.com/jobisoft/CategoryManager/pull/68/commits/d18b4d1505ad15e17b4d8c579f07ee65b2b3c9ac)

*Progress: Your add-on will work as before. All code which accessed the prefBranch can continue to do so and does not need to be touched. You now have a standard WebExtension options page, which is sending its preference requests to the prefBranch preference handler in the WebExtension background page.*

&nbsp;

## Next steps

This will be covered in the next tutorial:
* Replace all remaining calls to Thunderbird's prefBranch by `preferences.getPref()` and `preferences.setPref()` to send all of them to the preference handler in your background page.
* Replace `prefBranchHandler.js` by `localStorageHandler.js` to switch your preference storage back-end.