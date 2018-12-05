## Send message to other add-on
This is an advanced command that enables you to send messages to other add-ons, which then can be used to run other add-ons functionality, if the add-on supports it.

### Examples:

- The following configuration will open the "Manage Groups" page of [Simple Tab Groups](https://github.com/Drive4ik/simple-tab-groups).<br>
_Add-on ID:_ `simple-tab-groups@drive4ik`<br>
_Message:_ `{ "action": "open-manage-groups" }`<br>
_Parse message:_ On

- The following configuration will focus the next sibling tab without expanding its children in [Tree Style Tab](https://github.com/piroor/treestyletab). Visit the [Tree Style Tab API](https://github.com/piroor/treestyletab/wiki/API-for-other-addons) for more information.<br>
_Add-on ID:_ `treestyletab@piro.sakura.ne.jp`<br>
_Message:_ `{
  "type": "focus",
  "tab": "nextSibling",
  "silently": true 
}`<br>
_Parse message:_ On

- The following configuration will open a new temporary container from the [Temporary Containers](https://addons.mozilla.org/en/firefox/addon/temporary-containers/) add-on.<br>
_Add-on ID:_ `{c607c8df-14a7-4f28-894f-29e8722976af}`<br>
_Message:_ `{ "method": "createTabInTempContainer" }`<br>
_Parse message:_ On

### How to find out the Addon ID

There are several ways to find out the ID of an Add-on.
Opening `about:debugging` by typing it into the URL bar will display a list of your installed add-ons with their corresponding ID. Ensure that you take the extensions ID (highlighted with green in the screenshot) and not the internal UUID.

<img src="https://user-images.githubusercontent.com/13716661/43908693-ea93c204-9bf8-11e8-9334-9e2a2ae81a71.png"></img>


### Error: Not serializeable 
This means that the specified message string cannot be converted into a JavaScript object due to an incorrect syntax. To find the cause of the syntax error more easily you can use a JSON validator like [jsonlint](https://jsonlint.com/).

### Error: Missing recipient
This error occurs if the message cannot be delivered to the Add-on. Potential causes may be:
- the provided Add-on ID is incorrect (i.e. does not match the real Add-on ID)
- the Add-on is not listening for messages (i.e. does not support messages)
- the Add-on is disabled or not installed