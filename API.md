## Table of Contents
1. [Roles](#roles)
  1. [`roles.tab`](#tab)
  1. [`roles.tablist`](#tablist)
1. [Custom Elements](#custom-elements)
  1. [`<aria-accordion>`](#aria-accordion)
1. [Events](#events)
  1. [`events.all()`](#events-all)
  1. [`events.delegate()`](#delegate)
  1. [`events.keymap()`](#keymap)
  1. [`events.targetAdapter()`](#targetAdapter)
1. [Utilities](#utilities)
  1. [`getAncestor()`](#get-ancestor)
  1. [`uid()`](#uid)

## Roles
The `ariaTools.roles` namespace is an object with a key for each of the
implemented [ARIA roles].


### tab
[💻 view source](https://github.com/shawnbot/aria-tools/blob/master/lib/roles/tab.js)

The `ariaTools.roles.tab` namespace is the home of all things related to the
[ARIA `tab` role][tab]:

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

### tablist
[💻 view source](https://github.com/shawnbot/aria-tools/blob/master/lib/roles/tablist.js)

The `ariaTools.roles.tablist` namespace is the home of all things related to the
[ARIA `tablist` role][tablist]:

### `ariaTools.roles.tablist.setup(element)`
Set up a [tablist] element:

1. Sets a `role="tablist"` attribute.
1. Adds keyboard and mouse event listeners that select [tabs](#tab) and change
   focus, according to the rules laid out in the [ARIA Authoring Practices Guide]'s
   [accordion widget][ARIA accordion] definition.
1. Initializes the expanded tab(s), depending on the value of `aria-multiselectable`:
  * If `true`, leave tab expansion states as-is.
  * Otherwise:
    1. Determine the selected tab by querying `[role=tab][aria-expanded=true]`.
    1. If a selected tab exists, de-select the others.
    1. Otherwise, select the first tab.

### `ariaTools.roles.tablist.teardown(element)`
Removes event listeners added by [ariaTools.roles.tablist.setup()](#ariatoolsrolestablistsetupelement).

[ARIA]: https://www.w3.org/TR/wai-aria/
[ARIA roles]: https://www.w3.org/TR/wai-aria/roles
[ARIA Authoring Practices Guide]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/
[ARIA accordion]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#accordion

[tab]: https://www.w3.org/TR/wai-aria/roles#tab
[tablist]: https://www.w3.org/TR/wai-aria/roles#tablist
[tabpanel]: https://www.w3.org/TR/wai-aria/roles#tabpanel