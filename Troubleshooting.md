## Troubleshooting

This page contains common problems and their causes.

- [Gesturefy is not working at all.](#gesturefy-is-not-working-at-all)
- [The context menu opens after performing a gesture.](#the-context-menu-opens-after-performing-a-gesture)

***

### Gesturefy is not working at all.

Firefox can block add-ons on certain domains so called "quarantined domains". You have to [grant the permissions manually](https://support.mozilla.org/kb/quarantined-domains) if you want to use Gesturefy on these sites.

There are some websites and urls where Gesturefy cannot work due to the design of the add-on ecosystem. Please ensure to try out Gesturefy on a website that is **not** listed below before considering it as not working:
- [addons.mozilla.org](https://addons.mozilla.org/), [testpilot.firefox.com](https://testpilot.firefox.com/) and several more which you can find on [MDN](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_scripts)
- internal pages like `about:config`, `about:addons` etc.
- add-on related pages normally starting with `moz-extension://*`
- custom newtab- and homepages like Speed Dial
- any website's source code (`view-source:*`)
- on active reader mode
- other pages listed under [Illegal URLs](https://github.com/Robbendebiene/Gesturefy/wiki/Illegal-URL) except local files

***

### The context menu opens after performing a gesture.
There are two advanced settings that can prevent Gesturefy from suppressing the context menu. To ensure that these settings are not causing the problem type `about:config` into your adress bar to open the advanced config of Firefox.

Search for `dom.event.contextmenu.enabled` and make sure that the property is set to true.
If that does not help and you are on Linux or MacOS also check that `ui.context_menus.after_mouseup` is set to true.

