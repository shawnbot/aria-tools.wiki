### Generic Behaviors
These are low-level behaviors that may be composed to form richer interactions. They're stateless in the sense that state can _always_ be inferred from the value of elements' attributes.

* Expandable: a button (or [`[role=button]`][button] with [`[aria-controls]`][aria-controls] toggles the state of its target(s) with either [`aria-expanded`][aria-expanded] or [`aria-selected`][aria-selected] (still need to figure out when one or the other is used; maybe inferred by the targets' roles?)
* Sortable: elements with [`[aria-sort]`][aria-sort] trigger exclusive changes to their own `aria-sort` values, and those of their siblings.
* Selectable: depending on the value of [`[aria-multiselectable]`][aria-multiselectable], only one of a "set" of elements with the same role should be [expanded][aria-expanded] or [selected][aria-selected] at once.

### Roles
There are certain [ARIA roles][roles] that have explicitly defined behaviors based on their own properties and "owned" elements:

* tablist: [`[role=tablist]`][tablist] with two or more [`[role=tab]`][tab] elements, each of which with one or more [`[role=tabpanel]`][tabpanel] targets

### Widgets
[WAI-ARIA 1.0 Authoring Practices] describes the expected behavior of certain "widgets", which are collections of specific [ARIA roles][roles], relationships, and (often keyboard-driven) behaviors:

* [Accordion][accordion] = [`[role=tablist]`][tablist] + [`[aria-multiselectable=true]`][aria-multiselectable]
* [Alert](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#alert)
* [Auto complete](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#autocomplete)
* [Button](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#button) = [`[role=button]`][button] + [`[aria-pressed]`][aria-pressed]
* [Check box](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#checkbox) = [`[role=checkbox]`][checkbox] (implicit?) + [`[aria-checked]`][aria-checked]
* [Combo box](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#combobox) = [`[role=combobox]`][combobox]
* [Date picker](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#datepicker) = a table (or other element with descendants having [`[role=row]`][row]) and very specifically defined interactions
* [Modal dialog](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#dialog_modal)
* [Non-modal dialog](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#dialog_nonmodal)
* [Tooltip dialog](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#dialog_tooltip)
* [Drag and drop](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#draganddrop)
* [(Data) Grid](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#grid)
* [Listbox](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#Listbox)
* [Menu](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#menu) and [menu button](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#menubutton)
* [Popup menu](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#popupmenu)
* [Popup help](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#popuphelp)
* [Radio button](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#radiobutton)
* [Rich text editor](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#richtext)
* [Site navigator](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#Site_Navigator_General) in [tree](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#Site_Navigator_Tree) and [tabbed](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#Site_Navigator_Tabbed_Style) styles
* [Slider](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#slider) and [multi-thumb slider](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#slidertwothumb)
* [Spin button](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#spinbutton)
* [Tab panel](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#tabpanel)
* [Toolbar](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#toolbar)
* [Tooltip](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#tooltip)
* [Tree grid](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#treegrid) and [tree view](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#TreeView)
* [Window splitter](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#windowsplitter)
* [Wizard](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#wizard)

The authoring practices document explicitly [states](https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#reuse_comp_lib) that:

> Rich internet applications are complex to author. To save time, it is often faster to use existing widget libraries that implement WAI-ARIA and that have already gone through:
> 
> * extensive assistive technology testing
> * cross browser testing
> * testing to ensure that the widgets respond to desktop settings
> * testing to ensure that the widgets match a common keyboard style guide
>
> Some publicly available UI component libraries have already implemented WAI-ARIA. Authors can reuse such libraries to start developing accessible rich internet applications.

However, there don't appear to be many (if _any_) "widget libraries" that do all of the above.

[WAI-ARIA 1.0 Authoring Practices]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/
[roles]: https://www.w3.org/TR/wai-aria/roles
[button]: https://www.w3.org/TR/wai-aria/roles#button
[checkbox]: https://www.w3.org/TR/wai-aria/roles#checkbox
[aria-checked]: https://www.w3.org/TR/wai-aria/states_and_properties#aria-checked
[aria-controls]: https://www.w3.org/TR/wai-aria/states_and_properties#aria-controls
[aria-expanded]: https://www.w3.org/TR/wai-aria/states_and_properties#aria-expanded
[aria-multiselectable]: https://www.w3.org/TR/wai-aria/states_and_properties#aria-multiselectable
[aria-pressed]: https://www.w3.org/TR/wai-aria/states_and_properties#aria-pressed
[aria-selected]: https://www.w3.org/TR/wai-aria/states_and_properties#aria-selected
[aria-sort]: https://www.w3.org/TR/wai-aria/states_and_properties#aria-sort
[accordion]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#accordion
[tab]: https://www.w3.org/TR/wai-aria/roles#tab
[tablist]: https://www.w3.org/TR/wai-aria/roles#tablist
[tabpanel]: https://www.w3.org/TR/wai-aria/roles#tabpanel
[toolbar]: https://www.w3.org/TR/2013/WD-wai-aria-practices-20130307/#toolbar
[alert]: https://www.w3.org/TR/2011/CR-wai-aria-20110118/roles#alert
[alertdialog]: https://www.w3.org/TR/2011/CR-wai-aria-20110118/roles#alertdialog
[combobox]: https://www.w3.org/TR/wai-aria/roles#combobox
[row]: https://www.w3.org/TR/wai-aria/roles#row