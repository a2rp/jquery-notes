# Chapter 017 - Remove and Empty Elements

| [Previous: Chapter 016 - Add Elements to the Page](./016-add-elements-to-the-page.md) | [Course home](../README.md) | [Next: Chapter 018 - Toggle CSS Classes](./018-toggle-css-classes.md) |

**Section:** DOM and CSS  
**Prerequisites:** Basic jQuery selectors, methods, and HTML structure  
**Core idea:** .remove() deletes selected elements and their associated jQuery data and handlers. .empty() removes children but keeps the selected container. .detach() removes an element while preserving jQuery data for reuse.

## Example 1

~~~js
$("#old-banner").remove();
$("#results").empty();
~~~

## Example 2

~~~js
const $savedCard = $("#reusable-card").detach();
$("#archive").append($savedCard);
~~~

## Important details

Choose between removing a whole element and clearing only its contents. Detach is useful when a node will be reinserted with its handlers/data intact.

- Check whether the method is reading state or changing it.
- Keep dynamic values separate from markup and presentation.
- Confirm that the selector targets only the component you intend to change.

## Common mistake

Calling .empty() on a form, list, or app root can remove content the user still needs. Confirm the target selector and current contents first.

## Quick questions with answers

1. **Which method keeps the container but removes all children?** .empty().
2. **Which method is intended for temporarily removing and later reusing a node?** .detach().
3. **What should you verify before updating the DOM?** That the selection is correct and the value is safe for the chosen setter.

## Exercises with solved answers

### Exercise 1

Delete every element with class temporary.

**Solution:**

~~~js
$(".temporary").remove();
~~~

### Exercise 2

Why should user-provided values generally be set with a text/value method rather than injected as HTML?

**Solution:** Text/value setters do not interpret the value as markup, reducing injection risk and preserving the intended data/text distinction.

### Exercise 3

Name one way to debug an unexpected result.

**Solution:** Log the collection length, inspect the current value in the browser, and verify the selector and whether code runs after the element exists.

## Coding challenge: Add a Clear button that empties #results only after the user confirms, and updates #status.

**Solved solution:**

~~~js
$("#clear-results").on("click", function () {
  if (!window.confirm("Clear all results?")) return;
  $("#results").empty();
  $("#status").text("Results cleared.");
});
~~~

## Key takeaways

- .remove() deletes selected elements and their associated jQuery data and handlers. .empty() removes children but keeps the selected container. .detach() removes an element while preserving jQuery data for reuse.
- Choose the method that matches the DOM state you need to read or update.
- Prefer safe text insertion and reusable CSS classes over raw markup or scattered inline styles.

| [Previous: Chapter 016 - Add Elements to the Page](./016-add-elements-to-the-page.md) | [Course home](../README.md) | [Next: Chapter 018 - Toggle CSS Classes](./018-toggle-css-classes.md) |

## References

- [jQuery DOM removal methods](https://api.jquery.com/category/manipulation/dom-removal/)
