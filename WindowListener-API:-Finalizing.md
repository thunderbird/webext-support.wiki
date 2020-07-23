It is now time to move over to Thunderbird 78. 

In Thunderbird 78 all `*.xul` files have been renamed to `*.xhtml` files. You can either update the calls to `registerWindow()` in your background script or you can duplicate them and register both file types. The second option allows your add-on to run in Thunderbird 68 and Thunderbird 78. You must however add fallback checks for the internal changes from Thunderbird 68 to Thunderbird 78. As this complicates things, we suggest to not do that, but to release a "Thunderbird 78 only" version.

If your add-on includes any `*.xul` files of your own, which you use in your options page or any other dialog opened by your add-on, you need to rename those to `*.xhtml` as well. Otherwise they are not rendered correctly.

Furthermore you must implement all the changes required for XUL and API deprecations which are documented in the [update guide](https://developer.thunderbird.net/add-ons/updating/tb78/changes) on developer.thunderbird.net.