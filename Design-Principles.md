The goal of this project is to provide a low-level, vanilla JavaScript implementation of accessible interaction patterns that can be easily incorporated into any project. These tools employ specific design principles and techniques to achieve this goal:

1. The API is **[functional]**, which should ease the incorporation of the tools into other frameworks.
1. The API is **stateless**. State is derived from and implemented entirely with [ARIA roles], [states, and properties]. In other words, ARIA attributes are the only "hooks" necessary to enable accessible interactions.
1. The API encourages **progressive enhancement** by adding unspecified [roles][ARIA roles], [states, and properties] as needed.
1. **Event listeners are [delegated][event delegation]** to [ARIA roles], [states, and properties] with CSS attribute selectors, rather than element names or classes. Users are encouraged to style progressively enhanced elements using the same selectors.
1. **Most events are canceled** and their propagation is stopped, both to prevent unexpected content interactions (such as scrolling) and to enable nested components.

[ARIA roles]: https://www.w3.org/TR/wai-aria/roles
[event delegation]: https://davidwalsh.name/event-delegate
[Element.matches]: https://developer.mozilla.org/en-US/docs/Web/API/Element/matches
[functional]: https://en.wikipedia.org/wiki/Functional_programming
[states, and properties]: https://www.w3.org/TR/wai-aria/states_and_properties
