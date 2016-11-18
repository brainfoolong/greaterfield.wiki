# How to install the developer version
See https://github.com/brainfoolong/greaterfield#how-to-install-the-development-version-of-this-extension

# Steps to contribute code
* Before you even try to implement new features, first create an issue and talk with us what you want to contribute. Maybe it's a feature that we do not want to implement.
* After you've talked with us in the issue and we all think it's a good idea, you can start development.

# How to add a new features
New features are generally "new options" in the menu. This means you add a complete new features in the same way as the existing ones.

1. Name your option - Short and speaking name. Add the config key to `gf.config.keys`. Search for the doc comment `Configuration keys and handlers` to find it fast.

2. Add an `en` translation key for the config key. This means a title and description for the menu. Add it to `shared/translations/en.json` in the following manner: `config.youroptionname` and `config.youroptionname.info` (it's the description). Add it to the bottom, you don't have to sort it properly, we do that on release management.

3. Add a function that have the same name as your option to `gf.domchange.events`. This function than will fire everytime when something in the site DOM is changing. Have a look at existing domchange events to see how it is used and how to prevent unlimited insert's and such stuff. `isVirgin` you may notice pretty soon. Search for `All events that fires on domchange` to find it in the code.

4. If you want to turn your option in the menu into a clickable button (like themes) you have to add another function to `gf.config.handlers` with the same name as your option. This function will be executed when the user click on that button. Search for `The available config option click handlers` to find it in the code.

# Rules, usefull tips and hints
* You can use `gf.storage.set` or `gf.storage.get` to set or get something for the permanent storage. You can save arrays and simple objects too.
* Checkout `gf.frontend` for some nice frontend stuff like toasts, modals and such.
* Use ECMA 6 string literals to write multiline strings easily. You will find it often in our code.
* Do NOT load external javascript files, JSON is fine.
* Use jquery $ instead of native DOM functions and events, it's available everywhere and make the code much more readable and slim.