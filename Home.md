## Helpful Information

<em>Note: this extension requires some knowledge of css/jquery selectors.</em>

Each Shortcut has the following fields that can be defined.

### URL Expression

A (JavaScript implementation of regular expression syntax) regular expression that will match against the URL of the web page you are looking at.  This provides a means to restrict the web "spaces" that the shortcut key is valid for.  An empty URL Expression will match against all websites (i.e. .* will be used).

### Key Sequence

A key sequence is the combination of keys that must be pressed together to invoke the keyboard shortcut and therefore the Action Expression.  Keyboard shortcuts are in a form of key+another_key+yet_another_key.  For example, if you are using a PC and want to invoke a submit using the keys alt and s pressed together, you would enter alt+s as your key sequence.  Modifier keys are alt, shift, ctrl, meta (mac command key).  Try to stick to unused hotkeys in chrome and also consider avoiding key sequences used by other plugins that you have installed (such as vimium).

### Description

This is the human readable description or name for the shortcut. This should express what the sequence of actions associated with the shortcut does and how it can be expected to be used. This is helpful when exporting your shortcuts for others, or when you've gone away and forgotten what the shortcut was for.

### Actions

An action consists of a set of operations that will perform the action for the key sequence.  There are currently 4 possible operations (or commands).  Operations are expressed in the form of <operation_name>(<parameter>, <parameter>...).  Multiple expressions must be delimited by a semicolon (;).  All operations are invoked only on the <em>first</em> element that matches a query in an operation.

Actions use some form of [jQuery Selectors](https://api.jquery.com/category/selectors/) to find elements within the document. Additionally, the phrase "current-element" can be substituted a selector to find the element that the mouse cursor is currently over. This doesn't work in combination with a jQuery selector. You can use the :hover pseudo-class to denote the cursor hovering a more specific type of element. You would use "current-element" to match any element. *:hover matches all elements in the document. Also note that quotes around selectors are expressed as double quotes and quotes inside selectors are expressed as single quotes.

#### Action Types

_General rules_

The syntax of each command is described in my own form - which is roughly inspired by EBNF. I apologize if it doesn't make sense.

```
content-query-expression = el(query, [attributeName, regex]) or url([regex]) or selected([regex]);
query = jQuery-selector or "current-element";
templatedText = "{string-literal or variable-expression}";
```

_Commands_

| Name | Description | Syntax | Example |
| --- | --- | --- | --- |
| copy | copies into the clipboard the contents of a specified attribute or innerHTML of the element if an attribute is not provided. Additionally, a regex and be provided to match a portion of the text retrieved from the element contents or attribute. You can also copy from a portion of a url or from selected text | command = copy(content-query-expression) | copy(el("#input")); <br>copy(el("#input", "value", /.*/i)); <br>copy(url(/?q=[^&])); <br>copy(selected); |
| focus | focus on an element | command = focus(query); | focus("#searchbox"); |
| go | change the url to a location based on a url using values retrieved from elsewhere on the page | command = go(newWindow, templatedText, {text-value}); <br>newWindow = true or false;  <br>variable-expression = "${" + text-value-position + "}"; <br>text-value = content-query-expression;| go(false, "${0}${1}", el("#input1"), el("#input2", "value")); |
| hide | hide an element | command = hide(query); | hide(".annoyingElement"); |
| left-click | Invokes a left mouse click | command = left-click(query) or click(query); | left-click("#button"); |
| right-click | Invokes a right mouse click (contextmenu) | command = right-click(query) | right-click("#button"); |
| touch-start | Invokes a touch start on an element | command = touch-start(query) | touch-start("#button"); |
| set | Sets a value into an element or attribute | command = set(el(query, [attributeName]), templatedText, {content-query-expression}); | set(el(#name), "John Smith"); |
| wait | Provides a facility to wait until a particular query resolves to an element or for a maximum period of time before giving up.  Currently, wait sleeps a period of time dictated by minWaitTime, polls the DOM for the element and sleeps again if the element is not found.  If the query does resolve to an element, wait invokes the remaining operations. This operation is in the form wait(query, maxWaitTime, minWaitTime) where wait time is in milliseconds.  maxWaitTime and minWaitTime are optional parameters.  The default value for minWaitTime is 200 milliseconds.  The default value for maxWaitTime is 2 seconds. | command = wait(query, minWaitTime?, maxWaitTime?) <br>minWaitTime = number or empty-string<br> maxWaitTime = number or empty-string |  wait("div:contains('Finished')", 400, 4000); <br>wait("div:contains('Finished'); |

### Limitations

* At this point, shortcuts can only be invoked on iframes of the same origin as the current page due to the way that the extension sets up event listeners.
* The extension requires that you have the page document in focus when you press the appropriate key sequence. This is because the event listeners are added directly to the document.

### Examples

<table>
<thead>
<tr>
<th>Description</th>
<th>url expression</th>
<th>keys</th>
<th>action expression</th>
</tr>
<tbody>
<tr>
<td>Star or unstar current repository</td>
<td>https?://github.com/.*</td>
<td>ctrl+shift+s</td>
<td>click("button[aria-label*='Star this repository']")</td>
</tr>
</table>