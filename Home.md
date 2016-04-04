# KeyboardShortcuts Chrome Extension

[Available on the Chrome Store](https://chrome.google.com/webstore/detail/keyboardshortcuts/oiigclempgcopbccpbibeembdmbenpce)

## Introduction

The KeyboardShortcuts Chrome extension gives you the ability to add your own keyboard shortcuts (hotkeys) to any website. You can limit a keyboard shortcut to listen to pages from a targeted domain (See URL Expression) and execute when a page is in a particular state (See Run When) or enable the shortcut to be applied to all pages you visit. Each keyboard shortcut can execute one or more operations defined by you, the user. You can define operations such as click, touch, focus, copy to clipboard, go to a url, hide elements on the page, and set content or attribute values for elements on the page. Each operation can retrieve information from the page.

[Video demonstration](https://youtu.be/iJ31RtK74Sc)


## Helpful Information

Each Keyboard Shortcut has the following fields that can be defined.

### URL Expression

A regular expression that will match against the URL of the web page you are looking at.  This provides a means to restrict the web "spaces" that the shortcut key is valid for.  An empty URL Expression will match against all websites. The regular expression syntax is based on the JavaScript implementation of regular expressions.

### Key Sequence

The key sequence is the combination of keys that must be pressed together or in sequence to invoke the keyboard shortcut and therefore the Action Expression.  Keyboard shortcuts are in a form of key+another_key+yet_another_key for keys pressed together (e.g. alt+s, command+s) or key yet_another_key (e.g. v v) for keys pressed in sequence (one after another). For example, if you are using a PC and want to invoke a submit using the keys alt and s pressed together, you would enter alt+s as your key.  Modifier keys are alt (option), shift, ctrl, and meta (alias command).  Try to stick to unused hotkeys in Chrome and also consider avoiding key sequences used by other plugins that you have installed. 

### Description

This is the human readable description or name for the keyboard shortcut. This should express what the actions associated with your shortcut do and how it can be expected to be used. This is helpful when exporting your shortcuts for others.

### Run When

In some situations, you may want to run the actions for your shortcut key only when certain conditions are met in the state of page the user is on. If this field is empty, then the actions associated with the shortcut key will always execute. You can enter any expression that matches the *content-query-expression* as defined in the description for the **Actions** field to retrieve content. If your *content-query-expression* returns an empty value (e.g. '', "", undefined, null) then the actions of your shortcut key will not be run. E.g. *el("#myElement")* will retrieve the content of the element with ID myElement. You can also enclose the *content-query-expression* expression in not() for Run When. In this  case the expression will be negate and the actions will be run when content is not retrieved. E.g. *not(el("#myElement"))*

### Actions

#### Operations

An action consists of a set of operations that will perform the action for the keyboard shortcut.  Operations are expressed in the form of <operation_name>(<parameter>, <parameter>...).  Multiple operations must be delimited by a semicolon (;).  All operations are invoked only on the <em>first</em> element that matches a query in an operation.

#### Query Expressions

Operations use a variation of [jQuery Selectors](https://api.jquery.com/category/selectors/) and regular expressions to find matching elements within the document. The main difference from jQuery selectors is that quotes around the entire selector expression is expressed as double quotes and quotes inside expression are expressed as single quotes. For example, "*[data-automation-id='test']". All regular expression syntax is based on the JavaScript implementation of regular expressions.

There are two types of queries used by operations:

##### Queries to Find Elements
Query expressions used to find elements that the operation acts upon or changes are generally in the form of "jQuery-selector-expression" or "current-element".

###### Current-Element

The phrase "current-element" finds the element that the mouse cursor is currently over. "current-element" does not work in combination with jQuery selector features. You can use the :hover pseudo-class to denote the cursor hovering a more specific type of element. "current-element" is used to match any element that the mouse is over (*:hover matches the current element and all ancestor elements). 

##### Queries to Get Element Content
Query expressions used to retrieve content have the ability to retrieve content from "the innerHTML" of an element or from an element attribute. Additionally, the tool can retrieve only a portion of the innerHTML or attribute value by using a regular expression to limit the part of the content that is retrieved. These types of queries are generally in the form el("jquery-selector-to-find-element(s)", "attribute-name", /regex/flags). Only the first parameter is required. The second parameter can be left out for regex matches on the element's content.

Additional features include retrieving content from the page URL (in the form *url(/regex/flags)*) or text the user has currently highlighted (in the form *selected(/regex/flags)*). If the regular expression parameter is not provided, all content is retrieved.

#### Action Types

_General rules_

The syntax of each command is described in my own form - which is roughly inspired by EBNF. Please provide feedback if this form doesn't make sense.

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
<td>click("button[aria-label*='Star this repository']");</td>
</tr>
<tr>
<td>Open a google search in a new window/tab and place text user has selected in google's search box</td>
<td></td>
<td>a a</td>
<td>go(true, "https://www.google.com?q=${0}", selected());</td>
</tr>
<tr>
<td>Copy the contents of the current element (that user is hovering over)</td>
<td></td>
<td>alt+c</td>
<td>copy(el("current-element"));</td>
</tr>
<tr>
<td>Hide the current element (that user is hovering over)</td>
<td></td>
<td>alt+c</td>
<td>hide("current-element");</td>
</tr>
<tr>
<td>Set the contents of the current element (that user is hovering over) to be the page URL.</td>
<td></td>
<td>alt+s</td>
<td>set(el("current-element"), "My url ${0}", url());</td>
</tr>
</table>