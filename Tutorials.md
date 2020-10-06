Updating add-ons using the wrapper APIs provided by this repository should only be the first step, as these APIs are so-called Experiments which are only a temporary solution. We encourage add-on developers to continue the upgrade process to pure MailExtensions, following the tutorials listed below:

Each of these tutorials is designed so it can be completed in a short amount of time. Please contact us via our [support channels](https://developer.thunderbird.net/add-ons/community), if anything is unclear or you need further assistance:


### [Move add-on settings from nsIPrefBranch to local storage](https://github.com/thundernest/addon-developer-support/wiki/Tutorial:-Move-add-on-settings-from-nsIPrefBranch-to-local-storage)
This tutorial includes the following steps:
* migrate your own add-on settings into the local storage of your WebExtension
* update all functions accessing your stored settings to interact with the local storage of your WebExtension

This tutorial will not completely eliminate the usage of the `nsIPrefBranch` interface, as you could still be using some internal Thunderbird preferences. Please inform us about any internal preferences you need access to, so we can discuss making those available via MailExtension APIs.

This tutorial also shows how to load and save preferences in option pages, similar to the methods provided by the formerly used `preferencesBindings.js` script. Additionally it is shown, how to allow your users to import/export their add-on preferences from/to a local file.

**Note:** _This tutorial does not cover the migration from a XUL/XHTML options page to a WebExtension HTML options page. This will be done in a later tutorial._

### [Switch to the WebExtension i18n locale system](https://github.com/thundernest/addon-developer-support/wiki/Tutorial:-Switch-to-the-WebExtension-i18n-locale-system)

This tutorial includes the following steps:
* convert your `DTD` and `properties` locale files to the new WebExtension i18n JSON format
* remove usage of `DTD` files
* remove usage of `nsIStringBundle` and `properties` files

This tutorial also shows, how to automatically localize i18n locale strings in WebExtension HTML windows, like option pages, browser action pages or any other page created using the `windows` API.
