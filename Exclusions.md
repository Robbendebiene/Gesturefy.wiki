## Exclusions

Exclusions can be used to disable/exclude Gesturefy on certain domains via URL match patterns.

### URL match pattern:
A match pattern is composed of: `<scheme>://<host><path>`, where for example

_\<scheme>_ = `http` or `https`  
_\<host>_ = `www.example.com`  or `addons.mozilla.org`  
_\<path>_ = `/` or `/path/to/something/`  

In addition to that you can use wildcards `*` to match any number of characters.

### Examples:

* Disable Gesturefy on _mozilla.org_, its subdomains and subpages:  
`*://*.mozilla.org/*`

* Disable Gesturefy on _addons.mozilla.org_ and its subpages:  
`*://addons.mozilla.org/*`

* Disable Gesturefy on _https\://addons.mozilla.org_ and its subpages:  
`https://addons.mozilla.org/*`

* Disable Gesturefy only on _https\://addons.mozilla.org/firefox/addon/gesturefy/_:  
`https://addons.mozilla.org/firefox/addon/gesturefy/`

More information and examples can be found [here](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/Match_patterns). 