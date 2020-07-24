It is now time to move over to Thunderbird 78. 

In Thunderbird 78 all `*.xul` files have been renamed to `*.xhtml` files. So whenever you work with any of the built-in files, you need to adjust the file extension. If your add-on includes any `*.xul` files of your own, which you may use in dialogs and such, you need to rename those to `*.xhtml` as well. Otherwise they are not rendered correctly.

Furthermore you must implement all the changes required for XUL and API deprecations which are documented in the [update guide](https://developer.thunderbird.net/add-ons/updating/tb78/changes) on developer.thunderbird.net.