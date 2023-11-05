## Frequently asked questions

- [Does Gesturefy collect any private data or statistics?](#does-gesturefy-collect-any-private-data-or-statistics)
- [Where and how can I support Gesturefy?](#where-and-how-can-i-support-gesturefy)
- [How to install/test the latest GitHub version?](#how-to-installtest-the-latest-github-version)

***

### Does Gesturefy collect any private data or statistics?
Gesturefy only stores your configuration locally and does not collect nor send any private data. 

### Where and how can I support Gesturefy?

- Leave a kind review on the [Mozilla Add-ons Page](https://addons.mozilla.org/firefox/addon/gesturefy/reviews/?src=search)
- Help translate Gesturefy on [Crowdin](https://crowdin.com/project/gesturefy)
- [Donate here](https://www.betterplace.org/f35594)

### How to install/test the latest GitHub version?

First either [download](https://github.com/Robbendebiene/Gesturefy/archive/refs/heads/master.zip) and extract or clone the master branch.

For a temporary installation (will be uninstalled on browser restart)
1. go to `about:debugging#/runtime/this-firefox`
1. click the "load temporary add-on" button
1. choose the `manifest.json` inside Gesturefy's `src` directory

For a permanent installation (requires [Firefox Developer Edition](https://www.mozilla.org/de/firefox/developer/))
1. zip everything inside Gesturefy's `src` directory
1. got to `about:addons` 
1. click the "gear" icon button and select "Install add-on from file"
1. choose the zipped `src` directory