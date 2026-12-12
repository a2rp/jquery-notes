# Chapter 022 - Find Ancestor Elements

| [Previous: Chapter 021 - Traverse the DOM Tree](./021-traverse-the-dom-tree.md) | [Course home](../README.md) | [Next: Chapter 023 - Find Descendant Elements](./023-find-descendant-elements.md) |

**Section:** DOM traversal  
**Prerequisites:** Selectors and a basic understanding of HTML nesting  
**Core idea:** Use .parent() for one direct parent, .parents() for all ancestors, .parentsUntil() to stop before a boundary, and .closest() for the nearest matching element.

## Example 1

~~~js
const $direct = $("#email").parent();
const $all = $("#email").parents();
const $form = $("#email").closest("form");
~~~

## Example 2

~~~js
const $section = $("#item-7").parentsUntil("main", "section");
~~~

## Important details

.parent() returns one level. .parents(selector) can return multiple matching ancestors, ordered from nearest outward. .closest(selector) returns the first match including the starting element.

- Traversal starts with the current jQuery collection, not automatically with the whole document.
- Methods return a new collection of related elements and normally do not change the page by themselves.
- Follow traversal with a clear action such as .text(), .addClass(), or .remove().

## Common mistake

Using .parent() assumes exact markup nesting. .closest() is usually more resilient when you want the nearest component wrapper.

## Quick questions with answers

1. **Which method gets the nearest matching ancestor?** .closest().
2. **Which method can stop ancestor search before a boundary?** .parentsUntil().
3. **Does selecting related elements automatically change them?** No. Traversal selects them; a later method performs the update.

## Exercises with solved answers

### Exercise 1

Get the nearest form containing #phone.

**Solution:**

~~~js
const $form = $("#phone").closest("form");
~~~

### Exercise 2

A selector unexpectedly changes a similar widget elsewhere on the page. How can you reduce its scope?

**Solution:** Start from the component root, then use a traversal method such as .find(), .children(), or .closest().

### Exercise 3

You need the fourth element in a jQuery collection. Which zero-based index should .eq() receive?

**Solution:** Use .eq(3), because the first item has index 0.

## Coding challenge: For a click on .remove-item, remove its containing .cart-row but never remove the cart container.

**Solved solution:**

~~~js
$("#cart").on("click", ".remove-item", function () {
  $(this).closest(".cart-row").remove();
});
~~~

## Key takeaways

- Use .parent() for one direct parent, .parents() for all ancestors, .parentsUntil() to stop before a boundary, and .closest() for the nearest matching element.
- Choose a traversal method that describes the relationship you need.
- Narrow broad selections and verify the result before applying a destructive action.

| [Previous: Chapter 021 - Traverse the DOM Tree](./021-traverse-the-dom-tree.md) | [Course home](../README.md) | [Next: Chapter 023 - Find Descendant Elements](./023-find-descendant-elements.md) |

## References

- [jQuery parents](https://api.jquery.com/parents/)
