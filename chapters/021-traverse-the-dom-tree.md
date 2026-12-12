# Chapter 021 - Traverse the DOM Tree

| [Previous: Chapter 020 - Measure Element Dimensions](./020-measure-element-dimensions.md) | [Course home](../README.md) | [Next: Chapter 022 - Find Ancestor Elements](./022-find-ancestor-elements.md) |

**Section:** DOM traversal  
**Prerequisites:** Selectors and a basic understanding of HTML nesting  
**Core idea:** Traversal methods move from a known selection to related nodes: ancestors, descendants, siblings, or a filtered subset. Scope movement to the intended component.

## Example 1

~~~js
const $card = $("#profile").closest(".card");
const $links = $card.find("a");
~~~

## Example 2

~~~js
const $current = $(".selected");
const $next = $current.next(".step");
const $siblings = $current.siblings(".step");
~~~

## Important details

Start from a stable element and use a traversal method that describes the relationship. .closest() searches upward including the starting node; .find() searches downward through descendants.

- Traversal starts with the current jQuery collection, not automatically with the whole document.
- Methods return a new collection of related elements and normally do not change the page by themselves.
- Follow traversal with a clear action such as .text(), .addClass(), or .remove().

## Common mistake

A broad traversal such as .parents() or .find('*') can return more elements than intended. Narrow results with a selector or a known container.

## Quick questions with answers

1. **Which method searches upward for the nearest matching ancestor?** .closest(selector).
2. **Which method searches descendants?** .find(selector).
3. **Does selecting related elements automatically change them?** No. Traversal selects them; a later method performs the update.

## Exercises with solved answers

### Exercise 1

From #active-link, select the nearest ancestor with class menu-item.

**Solution:**

~~~js
const $item = $("#active-link").closest(".menu-item");
~~~

### Exercise 2

A selector unexpectedly changes a similar widget elsewhere on the page. How can you reduce its scope?

**Solution:** Start from the component root, then use a traversal method such as .find(), .children(), or .closest().

### Exercise 3

You need the fourth element in a jQuery collection. Which zero-based index should .eq() receive?

**Solution:** Use .eq(3), because the first item has index 0.

## Coding challenge: When an input changes, find its containing .field, add class has-value if it contains text, and remove that class otherwise.

**Solved solution:**

~~~js
$("#form").on("input", "input", function () {
  const hasValue = $(this).val().trim().length > 0;
  $(this).closest(".field").toggleClass("has-value", hasValue);
});
~~~

## Key takeaways

- Traversal methods move from a known selection to related nodes: ancestors, descendants, siblings, or a filtered subset. Scope movement to the intended component.
- Choose a traversal method that describes the relationship you need.
- Narrow broad selections and verify the result before applying a destructive action.

| [Previous: Chapter 020 - Measure Element Dimensions](./020-measure-element-dimensions.md) | [Course home](../README.md) | [Next: Chapter 022 - Find Ancestor Elements](./022-find-ancestor-elements.md) |

## References

- [jQuery traversing](https://api.jquery.com/category/traversing/)
