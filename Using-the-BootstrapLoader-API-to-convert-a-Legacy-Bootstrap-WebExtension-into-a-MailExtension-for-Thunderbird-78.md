Thunderbird 78 usually requires significant changes to add-ons, such as the locale and preference system as well converting XUL documents to HTML. Furthermore, the new WebExtension technology does not yet provide all the functions which are available to add-ons by using legacy Thunderbird APIs.

To support developers, we created the BootstrapLoader API which does not require all of these changes, just to get the add-on running in Thunderbird 78 again. The goal is to get as many add-ons compatible with the current ESR version, so the users can continue to work with their beloved add-ons.

The update process using the BootstrapLoader API is described step by step in this manual.

1. [Getting Started](https://github.com/thundernest/addon-developer-support/wiki/BootstrapLoader-API:-Getting-Started)
> The first steps will be done while still using Thunderbird 68. We remove the legacy flag and setup the BootstrapLoader API.

2. [Adjusting the bootstrap script](https://github.com/thundernest/addon-developer-support/wiki/BootstrapLoader-API:-Adjusting-the-bootstrap-script)
> The BootstrapLoader API does not support all features of the original bootstrap loader of Thunderbird 68 and requires a few changes to your bootstrap script.

3. [Finalizing](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Finalizing)
> In the last step we switch over to Thunderbird 78 and deal with internal changes since Thunderbird 68.

_Please note: Updating with the BootstrapLoader API should only be the first step, as it is an [experimental API](https://thunderbird-webextensions.readthedocs.io/en/latest/how-to/experiments.html) which is only a temporary solution. We encourage and try to help add-on developers to continue the upgrade process to a pure MailExtension. After the initial conversion we will create little "rainy day" update guides, to get the legacy components out piece by piece._