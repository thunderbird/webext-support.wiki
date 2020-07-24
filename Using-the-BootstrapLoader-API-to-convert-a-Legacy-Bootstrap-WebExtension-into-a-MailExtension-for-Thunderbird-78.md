The update process using the BootstrapLoader API is described step by step in this manual.

1. [Getting Started](https://github.com/thundernest/addon-developer-support/wiki/BootstrapLoader-API:-Getting-Started)
> The first steps will be done while still using Thunderbird 68. We remove the legacy flag and setup the BootstrapLoader API.

2. [About bootstrap.js](https://github.com/thundernest/addon-developer-support/wiki/BootstrapLoader-API:-About-bootstrap.js)
> The BootstrapLoader API does not support all features of the original bootstrap loader of Thunderbird 68 and requires a few changes to your bootstrap.js script.

3. [Finalizing](https://github.com/thundernest/addon-developer-support/wiki/BootstrapLoader-API:-Finalizing)
> In the last step we switch over to Thunderbird 78 and deal with internal changes since Thunderbird 68.

_Please note: Updating with the BootstrapLoader API should only be the first step, as it is an [experimental API](https://thunderbird-webextensions.readthedocs.io/en/latest/how-to/experiments.html) which is only a temporary solution. We encourage and try to help add-on developers to continue the upgrade process to a pure MailExtension. After the initial conversion we will create little "rainy day" update guides, to get the legacy components out piece by piece._