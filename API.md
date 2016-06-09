# API Reference

1. [Roles](#roles)
  1. [`roles.tab`](#tab)
    1. [`roles.tab.setup()`](#tab-setup)
    1. [`roles.tab.teardown()`](#tab-teardown)
  1. [`roles.tablist`](#tablist)
    1. [`roles.tablist.setup()`](#tablist-setup)
    1. [`roles.tablist.teardown()`](#tablist-teardown)
1. [Custom Elements](#custom-elements)
  1. [`<aria-accordion>`](#aria-accordion)
    1. [`accordion.selectTab()`](#accordion-selectTab)
    1. [`accordion.selectTabByIndex()`](#accordion-selectTabByIndex)
    1. [`accordion.selectTabByPanelId()`](#accordion-selectTabByPanelId)
    1. [`accordion.tabs`](#accordion-tabs)
    1. [`accordion.panels`](#accordion-panels)
1. [Events](#events)
  1. [`events.all()`](#events-all)
  1. [`events.delegate()`](#events-delegate)
  1. [`events.keymap()`](#events-keymap)
  1. [`events.targetAdapter()`](#events-targetAdapter)
1. [Utilities](#utilities)
  1. [`getAncestor()`](#get-ancestor)
  1. [`uid()`](#uid)

# Roles
The `ariaTools.roles` namespace is an object with a key for each of the implemented [ARIA roles].


## tab
[💻 view source](https://github.com/shawnbot/aria-tools/blob/master/lib/roles/tab.js)

The `ariaTools.roles.tab` namespace is the home of all things related to the [ARIA `tab` role][tab]:

### <a name="tab-setup"></a>`ariaTools.roles.tab.setup(element)`
Initializes a [tab] element.

```js
// e.g. to setup all tab roles in a document
[].forEach.call(document.querySelectorAll('[role=tab]'), function(tab) {
  ariaTools.roles.tab.setup(tab);
});
```

This:
1. Sets the `role="tab"` attribute.
1. Determines the tab's _target_ (usually, but not necessarily, a [tabpanel]), according to the element id declared in its `aria-controls` attribute.
  * 🚨 **If the tab does not have an `aria-controls` attribute, or no element exists with that id, an error will be thrown.**
1. Updates the expanded state of the tab and its target, depending on the value of `aria-expanded`:
  * If `true`, its corresponding tabpanel gets `aria-expanded="true"`, `aria-hidden="false"`, and `tabindex="0"`.
  * Otherwise, its corresponding tabpanel gets `aria-expanded="false"`, `aria-hidden="true"`, and `tabindex="-1"`.
1. If the target does not have an `aria-labelledby` attribute, it is set to the id of the tab.
  * If the tab does not have an id, it is given a new one, guaranteed to be [unique](#uid).

## tablist
[💻 view source](https://github.com/shawnbot/aria-tools/blob/master/lib/roles/tablist.js)

The `ariaTools.roles.tablist` namespace is the home of all things related to the [ARIA `tablist` role][tablist]:

### <a name="tablist-setup"></a>`ariaTools.roles.tablist.setup(element)`
Set up a [tablist] element.

```js
// e.g. to setup all tab roles in a document
[].forEach.call(document.querySelectorAll('[role=tablist]'), function(tab) {
  ariaTools.roles.tablist.setup(tab);
});
```

This:
1. Sets a `role="tablist"` attribute.
1. Adds keyboard and mouse event listeners that select [tabs](#tab) and change focus, according to the rules laid out in the [ARIA Authoring Practices Guide]'s [accordion widget][ARIA accordion] definition.
1. Initializes the expanded tab(s), depending on the value of `aria-multiselectable`:
  * If `true`, leave tab expansion states as-is.
  * Otherwise:
    1. Determine the selected tab by querying `[role=tab][aria-expanded=true]`.
    1. If a selected tab exists, de-select the others.
    1. Otherwise, select the first tab.

### <a name="tablist-teardown"></a>`ariaTools.roles.tablist.teardown(element)`
Removes event listeners added by [ariaTools.roles.tablist.setup()](#ariatoolsrolestablistsetupelement).

# Custom Elements

## `<aria-accordion>`
[💻 view source](https://github.com/shawnbot/aria-tools/blob/master/elements/accordion.js)

This [HTML custom element][custom elements] implements the [accordion][ARIA accordion] interface defined in the [ARIA Authoring Practices Guide]. These elements are intended to be accessible and interactive out of the box, with some caveats:

* 🚨 **If you nest `<aria-accordion>` elements, all bets are off because the selectors used to determine which tabs are "owned" by each accordion will include the tabs of descendants.**

The DOM elements have the following prototype methods and properties, given an `accordion` element, e.g.

```js
var accordion = document.querySelector('aria-accordion');
```

### <a name="accordion-selectTab"></a>`accordion.selectTab(tab)`
Selects a [tab] element by reference.

### <a name="accordion-selectTabByIndex"></a>`accordion.selectTabByIndex(index)`
Selects a [tab] by its (zero-based) index in the list of existing tabs.

### <a name="accordion-selectTabByPanelId"></a>`accordion.selectTabByPanelId(id)`
Selects a [tab] according to the id of the panel that it controls, according to the `aria-controls` attribute.

### <a name="accordion-tabs"></a>`accordion.tabs`
Get an Array of the [tab] elements in this accordion.

### <a name="accordion-panels"></a>`accordion.panels`
Get an Array of the "panel" elements in this accordion, which may or may not have the [tabpanel] role.

# Events
The `ariaTools.events` namespace contains event helper functions used by the role and element implementations.

## <a name="events-all"></a> `ariaTools.events.all(...callbacks)`
Returns a function that calls all of the provided callback functions, and short-circuits if any of them return `false`. This is used to create singular event handlers for each event type that can handle multiple delegations:

```js
var events = require('aria-tools').events;
var clickButton = events.delegate('button', click);
var clickLink = events.delegate('a:link', click);
document.body.addEventListener('click', events.all(clickButton, clickLink));
```

## <a name="events-delegate"></a> `ariaTools.events.delegate(selector, callback)`
Returns an event handler function that only calls the `callback` function if the event target [matches][Element.matches] the given CSS `selector`.

```js
var events = require('aria-tools').events;
var click = events.delegate('button', function(event) {
  // event.target.matches('button') === true
});
document.body.addEventListener('click', click);
```

📓 Delegated callbacks will always have the same `this`. You can access the element that dispatched the event with `event.target`.

## <a name="events-keymap"></a> `ariaTools.events.keymap(map)`
Returns an event handler function that calls all callbacks for which the event's [key][KeyboardEvent.key] and [modifiers][KeyboardEvent.getModifierState] match keys in the map:

```js
var events = require('aria-tools').events;
var onkeydown = events.keymap({
  'ArrowUp': function(e) { console.log('arrow up'); },
  'PageUp':  function(e) { console.log('page up'); }
});
document.body.addEventListener('keydown', onkeydown);
```

The `Alt`, `Control`, `Meta`, and `Shift` [modifiers][KeyboardEvent.getModifierState] are supported as prefixes in the key name followed by `+`, e.g. `Alt+ArrowRight`, `Control+PageDown`, `Shift+ArrowRight`. To match multiple modifiers, specify the modifiers in alphabetical order, e.g. `Alt+Control+PageDown`.

## <a name="events-targetAdapter"></a> `ariaTools.events.targetAdapter(callback)`
This is a shorthand that returns a function which calls the `callback` function with the first argument's (presumably an Event) `target`. This is used to wrap functions like [tablist.selectTab()](#tablist-selectTab), which take an Element as their first argument, so that they can be passed as event listeners.

# Utilities
These are functions that didn't deserve their own namespaces. 😢 

## <a name="get-ancestor"></a> `ariaTools.getAncestor(element, selector)`
Returns the first ancestor (parent, grandparent, etc.) of `element` that matches the given CSS `selector`. This is used to determine the role-specific ancestor for elements with a child role, such as the [tablist] containing a given [tab].

## <a name="uid"></a> `ariaTools.uid(prefix='aria-')`
Returns a guaranteed unique id with an optional prefix. The id is based on the current millisecond time `Date.now()` and an incrementing index, encoded as a string in base 36.

[ARIA]: https://www.w3.org/TR/wai-aria/
[ARIA roles]: https://www.w3.org/TR/wai-aria/roles
[ARIA Authoring Practices Guide]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/
[ARIA accordion]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#accordion
[custom elements]: https://www.w3.org/TR/custom-elements/
[tab]: https://www.w3.org/TR/wai-aria/roles#tab
[tablist]: https://www.w3.org/TR/wai-aria/roles#tablist
[tabpanel]: https://www.w3.org/TR/wai-aria/roles#tabpanel
[Element.matches]: https://developer.mozilla.org/en-US/docs/Web/API/Element/matches
[KeyboardEvent.key]: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key
[KeyboardEvent.getModifierState]: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/getModifierState