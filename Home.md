## Helpful Information

<em>Note: this extension requires some knowledge of css/jquery selectors.</em>

### URL Expression

A (JavaScript implementation of regular expression syntax) regular expression that will match against the URL of the web page you are looking at.  This provides a means to restrict the web "spaces" that the shortcut key is valid for.  An empty URL Expression will match against all websites (i.e. .* will be used).

### Key Sequence

A key sequence is the combination of keys that must be pressed together to invoke the keyboard shortcut and therefore the Action Expression.  Keyboard shortcuts are in a form of key+another_key+yet_another_key.  For example, if you are using a PC and want to invoke a submit using the keys alt and s pressed together, you would enter alt+s as your key sequence.  Modifier keys are alt, shift, ctrl, meta (mac command key).  Try to stick to unused hotkeys in chrome and also consider avoiding key sequences used by other plugins (such as vimium).

### Actions

An action consists of a set of operations that will perform the action for the key sequence.  There are currently 4 possible operations (or commands).  Operations are expressed in the form of <operation_name>(<parameter>, <parameter>...).  Multiple expressions must be delimited by a semicolon (;).  All operations are invoked only on the <em>first</em> element that matches a query in an operation.

* click - Invokes a left mouse click.  This operation is in the form click(query)
* right-click - Invokes a right mouse click.  This operation is in the form right-click(query)
* wait - Provides a facility to wait until a particular query resolves to an element or for a maximum period of time before giving up.  Currently, wait sleeps a period of time dictated by minWaitTime, polls the DOM for the element and sleeps again if the element is not found.  If the query does resolve to an element, wait invokes the remaining operations. This operation is in the form wait(query, maxWaitTime, minWaitTime) where wait time is in milliseconds.  maxWaitTime and minWaitTime are optional parameters.  The default value for minWaitTime is 400 milliseconds.  The default value for maxWaitTime is 4 seconds.
* copy - copies into the clipboard the contents of a specified attribute or innerText of the element if an attribute is not provided. This operation is in the form copy(query, attributeName)
* hover - hovers over an element
* focus - invokes a focus event on an element

All queries are expressed in jquery selector syntax.  At this point in time, double quotes must surround the query and single quotes must be used inside the query.  I'm hoping to improve the parsing of action expressions in future so this limitation should go away.  For more information about jquery selectors, see [JQuery Selectors](http://api.jquery.com/category/selectors/)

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