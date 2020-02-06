## Execute user script
This is an advanced command that executes custom JavaScript code in the current webpage.

**Make sure that your code does not contain any sensitive data!**


***


### Where is the danger?
In JavaScript every global function is essentially a property of the window object and thus can be overwritten by any JavaScript code that is running on the webpage. This is great if you want to tamper with the page, but in return also means that the page can tamper with your code.

This does not mean that the webpage can do anything it couldn't have done without your code. So there is no real danger. It may break your code, make it behave differently or read your function parameters, but that's it. The last part is the main reason you shouldn't include any sensitive data in you script.

Visit [MDN](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/Content_scripts#Using_eval_in_content_scripts) for an example.

### Developer Information:



### Examples: