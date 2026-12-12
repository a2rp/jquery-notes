# Chapter 019 - Read and Change CSS Styles

| [Previous: Chapter 018 - Toggle CSS Classes](./018-toggle-css-classes.md) | [Course home](../README.md) | [Next: Chapter 020 - Measure Element Dimensions](./020-measure-element-dimensions.md) |

**Section:** DOM and CSS  
**Prerequisites:** Basic jQuery selectors, methods, and HTML structure  
**Core idea:** The .css() method reads a computed style or sets one or more inline styles. Prefer classes for reusable visual states; use .css() when a value truly depends on runtime data.

## Example 1

~~~js
const color = $("#notice").css("color");
console.log(color);
~~~

## Example 2

~~~js
$("#box").css({
  width: "12rem",
  opacity: 0.8,
  borderColor: "teal"
});
~~~

## Important details

.css(property) generally returns the computed value for the first element. Setting styles writes inline styles, which can override stylesheet rules and make designs harder to maintain.

- Check whether the method is reading state or changing it.
- Keep dynamic values separate from markup and presentation.
- Confirm that the selector targets only the component you intend to change.

## Common mistake

Do not use .css() to store application state. Use a class, data field, or explicit JavaScript state instead.

## Quick questions with answers

1. **What does .css('color') read?** The computed color value of the first matched element.
2. **How can several CSS properties be set at once?** Pass an object of property/value pairs to .css().
3. **What should you verify before updating the DOM?** That the selection is correct and the value is safe for the chosen setter.

## Exercises with solved answers

### Exercise 1

Set #progress width to 60% and opacity to 0.9.

**Solution:**

~~~js
$("#progress").css({ width: "60%", opacity: 0.9 });
~~~

### Exercise 2

Why should user-provided values generally be set with a text/value method rather than injected as HTML?

**Solution:** Text/value setters do not interpret the value as markup, reducing injection risk and preserving the intended data/text distinction.

### Exercise 3

Name one way to debug an unexpected result.

**Solution:** Log the collection length, inspect the current value in the browser, and verify the selector and whether code runs after the element exists.

## Coding challenge: Use a numeric score from 0 to 100 to update a progress bar width, and set an accessible text label separately.

**Solved solution:**

~~~js
const score = Math.max(0, Math.min(100, Number($("#score").val()) || 0));
$("#progress").css("width", score + "%");
$("#progress-label").text("Progress: " + score + "%");
~~~

## Key takeaways

- The .css() method reads a computed style or sets one or more inline styles. Prefer classes for reusable visual states; use .css() when a value truly depends on runtime data.
- Choose the method that matches the DOM state you need to read or update.
- Prefer safe text insertion and reusable CSS classes over raw markup or scattered inline styles.

| [Previous: Chapter 018 - Toggle CSS Classes](./018-toggle-css-classes.md) | [Course home](../README.md) | [Next: Chapter 020 - Measure Element Dimensions](./020-measure-element-dimensions.md) |

## References

- [jQuery css](https://api.jquery.com/css/)
