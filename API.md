# API Reference

1. [Roles](#roles)
  1. [`roles.tab`](#tab)
    1. [`roles.tab.setup()`](#ariatoolsrolestabsetupelement)
    1. [`roles.tab.teardown()`](#ariatoolsrolestabteardownelement)
  1. [`roles.tablist`](#tablist)
    1. [`roles.tablist.setup()`](#ariatoolsrolestablistsetupelement)
    1. [`roles.tablist.teardown()`](#ariatoolsrolestablistteardownelement)
1. [Custom Elements](#custom-elements)
  1. [`<aria-accordion>`](#aria-accordion)
    1. [`accordion.selectTab()`](#accordionselecttabtab)
    1. [`accordion.selectTabByIndex()`](#accordionselecttabbyindexindex)
    1. [`accordion.selectTabByPanelId()`](#accordionselecttabbypanelidid)
    1. [`accordion.tabs`](#accordiontabs)
    1. [`accordion.panels`](#accordionpanels)
1. [Events](#events)
  1. [`events.all()`](#events-all)
  1. [`events.delegate()`](#delegate)
  1. [`events.keymap()`](#keymap)
  1. [`events.targetAdapter()`](#targetAdapter)
1. [Utilities](#utilities)
  1. [`getAncestor()`](#get-ancestor)
  1. [`uid()`](#uid)

# Roles
The `ariaTools.roles` namespace is an object with a key for each of the implemented [ARIA roles].


## tab
[💻 view source](https://github.com/shawnbot/aria-tools/blob/master/lib/roles/tab.js)

The `ariaTools.roles.tab` namespace is the home of all things related to the [ARIA `tab` role][tab]:

### `ariaTools.roles.tab.setup(element)`
Initializes a [tab] element:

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

### `ariaTools.roles.tablist.setup(element)`
Set up a [tablist] element:

1. Sets a `role="tablist"` attribute.
1. Adds keyboard and mouse event listeners that select [tabs](#tab) and change focus, according to the rules laid out in the [ARIA Authoring Practices Guide]'s [accordion widget][ARIA accordion] definition.
1. Initializes the expanded tab(s), depending on the value of `aria-multiselectable`:
  * If `true`, leave tab expansion states as-is.
  * Otherwise:
    1. Determine the selected tab by querying `[role=tab][aria-expanded=true]`.
    1. If a selected tab exists, de-select the others.
    1. Otherwise, select the first tab.

### `ariaTools.roles.tablist.teardown(element)`
Removes event listeners added by [ariaTools.roles.tablist.setup()](#ariatoolsrolestablistsetupelement).

# Custom Elements

## `<aria-accordion>`
[💻 view source](https://github.com/shawnbot/aria-tools/blob/master/elements/accordion.js)

This [HTML custom element][custom elements] implements the [accordion][ARIA accordion] interface defined in the [ARIA Authoring Practices Guide]. These elements are intended to be accessible and interactive out of the box, with some caveats:

* 🚨 **If you nest `<aria-accordion>` elements, all bets are off because the selectors used to determine which tabs are "owned" by each accordion will include the tabs of descendants.**

The DOM elements have the following prototype methods and properties:

### `Accordion.prototype.selectTab(tab)`
Selects a [tab] element by reference.

### `Accordion.prototype.selectTabByIndex(index)`
Selects a [tab] by its (zero-based) index in the list of existing tabs.

### `Accordion.prototype.selectTabByPanelId(id)`
Selects a [tab] according to the id of the panel that it controls, according to the `aria-controls` attribute.

### `Accordion.prototype.tabs`
Get an Array of the [tab] elements in this accordion.

### `Accordion.prototype.panels`
Get an Array of the "panel" elements in this accordion, which may or may not have the [tabpanel] role.

# Events

## `ariaTools.events.all(...callbacks)` <a name="events-all"></a>

## `ariaTools.events.delegate(selector, callback)` <a name="delegate"></a>

## `ariaTools.events.keymap(map)` <a name="keymap"></a>

## `ariaTools.events.targetAdapter(callback)`

# Utilities

## `ariaTools.getAncestor()`

## `ariaTools.uid(prefix='aria-')`


[ARIA]: https://www.w3.org/TR/wai-aria/
[ARIA roles]: https://www.w3.org/TR/wai-aria/roles
[ARIA Authoring Practices Guide]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/
[ARIA accordion]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#accordion
[custom elements]: https://www.w3.org/TR/custom-elements/
[tab]: https://www.w3.org/TR/wai-aria/roles#tab
[tablist]: https://www.w3.org/TR/wai-aria/roles#tablist
[tabpanel]: https://www.w3.org/TR/wai-aria/roles#tabpanel