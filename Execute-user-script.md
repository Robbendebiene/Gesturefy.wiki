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

* **Go to root URL**<br>
`window.location = "/"`

* **Scroll left and right (for wheel Gestures)**<br>
Scroll right: `document.scrollingElement.scrollLeft += 15`<br>
Scroll left: `document.scrollingElement.scrollLeft -= 15`



* **Hide element on page**<br>

      // define global history variable
      if (!window._elementHidingHistory) window._elementHidingHistory = [];

      // push current element state to history
      window._elementHidingHistory.push({
        targetElement: TARGET,
        originalValue: TARGET.style.getPropertyValue("display"),
        originalPriority: TARGET.style.getPropertyPriority("display"),
      });
      // hide element
      TARGET.style.setProperty("display", "none", "important");

* **Undo hide element**<br>

      // check if global history variable is defined and not empty
      if (window._elementHidingHistory && window._elementHidingHistory.length > 0) {
        // get last history entry
        const elementHidingHistoryEntry = window._elementHidingHistory.pop();
        // show element
        elementHidingHistoryEntry.targetElement.style.removeProperty("display");
        // apply original display styles if any
        elementHidingHistoryEntry.targetElement.style.setProperty(
	      "display",
	      elementHidingHistoryEntry.originalValue,
	      elementHidingHistoryEntry.originalPriority
        );
      }
