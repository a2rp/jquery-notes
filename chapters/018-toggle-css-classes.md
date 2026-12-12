# Chapter 018 - Toggle CSS Classes

| [Previous: Chapter 017 - Remove and Empty Elements](./017-remove-and-empty-elements.md) | [Course home](../README.md) | [Next: Chapter 019 - Read and Change CSS Styles](./019-read-and-change-css-styles.md) |

**Section:** DOM and CSS  
**Prerequisites:** Basic jQuery selectors, methods, and HTML structure  
**Core idea:** Classes separate presentation from behavior. Add, remove, toggle, or test classes with .addClass(), .removeClass(), .toggleClass(), and .hasClass().

## Example 1

~~~js
$("#notice").addClass("success");
$("#notice").removeClass("warning");
~~~

## Example 2

~~~js
$("#theme-button").on("click", function () {
  $("body").toggleClass("dark-theme");
});
~~~

## Important details

Let CSS define what a class looks like and let JavaScript decide when the class applies. A stateful toggle can take a boolean argument to set the state explicitly.

- Check whether the method is reading state or changing it.
- Keep dynamic values separate from markup and presentation.
- Confirm that the selector targets only the component you intend to change.

## Common mistake

A blind toggle can reverse the intended state after repeated or unrelated events. If you know the target state, pass true or false to toggleClass().

## Quick questions with answers

1. **What does .hasClass('active') return?** A boolean telling whether the selection has the class.
2. **How can toggleClass set an explicit state?** Pass true to add the class or false to remove it.
3. **What should you verify before updating the DOM?** That the selection is correct and the value is safe for the chosen setter.

## Exercises with solved answers

### Exercise 1

Ensure #menu has class open when the variable isOpen is true.

**Solution:**

~~~js
$("#menu").toggleClass("open", isOpen);
~~~

### Exercise 2

Why should user-provided values generally be set with a text/value method rather than injected as HTML?

**Solution:** Text/value setters do not interpret the value as markup, reducing injection risk and preserving the intended data/text distinction.

### Exercise 3

Name one way to debug an unexpected result.

**Solution:** Log the collection length, inspect the current value in the browser, and verify the selector and whether code runs after the element exists.

## Coding challenge: Implement a selected state for each .choice button so clicking one marks only that button selected.

**Solved solution:**

~~~js
$(".choice").on("click", function () {
  $(".choice").removeClass("selected").attr("aria-pressed", "false");
  $(this).addClass("selected").attr("aria-pressed", "true");
});
~~~

## Key takeaways

- Classes separate presentation from behavior. Add, remove, toggle, or test classes with .addClass(), .removeClass(), .toggleClass(), and .hasClass().
- Choose the method that matches the DOM state you need to read or update.
- Prefer safe text insertion and reusable CSS classes over raw markup or scattered inline styles.

| [Previous: Chapter 017 - Remove and Empty Elements](./017-remove-and-empty-elements.md) | [Course home](../README.md) | [Next: Chapter 019 - Read and Change CSS Styles](./019-read-and-change-css-styles.md) |

## References

- [jQuery addClass and removeClass](https://api.jquery.com/category/manipulation/class-attribute/)
