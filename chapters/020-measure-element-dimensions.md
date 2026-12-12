# Chapter 020 - Measure Element Dimensions

| [Previous: Chapter 019 - Read and Change CSS Styles](./019-read-and-change-css-styles.md) | [Course home](../README.md) | [Next: Chapter 021 - Traverse the DOM Tree](./021-traverse-the-dom-tree.md) |

**Section:** DOM and CSS  
**Prerequisites:** Basic jQuery selectors, methods, and HTML structure  
**Core idea:** jQuery dimension methods report different box-model measurements. Choose content size, padding-inclusive size, border-inclusive size, or document position deliberately.

## Example 1

~~~js
const contentWidth = $("#card").width();
const innerWidth = $("#card").innerWidth();
const outerWidth = $("#card").outerWidth();
~~~

## Example 2

~~~js
const pagePosition = $("#card").offset();
const parentPosition = $("#card").position();
console.log(pagePosition.top, parentPosition.left);
~~~

## Important details

.width()/.height() measure content dimensions; .innerWidth()/.innerHeight() include padding; .outerWidth()/.outerHeight() include borders and optionally margins. .offset() is document-relative; .position() is relative to the offset parent.

- Check whether the method is reading state or changing it.
- Keep dynamic values separate from markup and presentation.
- Confirm that the selector targets only the component you intend to change.

## Common mistake

Window resizing and hidden elements can change measurements. Measure after layout is available and avoid repeatedly reading/writing dimensions in a tight loop.

## Quick questions with answers

1. **Which method includes padding but excludes border?** .innerWidth() or .innerHeight().
2. **Which method returns document-relative coordinates?** .offset().
3. **What should you verify before updating the DOM?** That the selection is correct and the value is safe for the chosen setter.

## Exercises with solved answers

### Exercise 1

Read the border-inclusive width of #panel.

**Solution:**

~~~js
const widthWithBorder = $("#panel").outerWidth();
~~~

### Exercise 2

Why should user-provided values generally be set with a text/value method rather than injected as HTML?

**Solution:** Text/value setters do not interpret the value as markup, reducing injection risk and preserving the intended data/text distinction.

### Exercise 3

Name one way to debug an unexpected result.

**Solution:** Log the collection length, inspect the current value in the browser, and verify the selector and whether code runs after the element exists.

## Coding challenge: On window resize, show the available viewport width and the outer width of #content in #dimensions.

**Solved solution:**

~~~js
function updateDimensions() {
  const viewportWidth = $(window).width();
  const contentWidth = $("#content").outerWidth();
  $("#dimensions").text(
    "Viewport: " + viewportWidth + "px; content: " + contentWidth + "px"
  );
}
$(window).on("resize", updateDimensions);
updateDimensions();
~~~

## Key takeaways

- jQuery dimension methods report different box-model measurements. Choose content size, padding-inclusive size, border-inclusive size, or document position deliberately.
- Choose the method that matches the DOM state you need to read or update.
- Prefer safe text insertion and reusable CSS classes over raw markup or scattered inline styles.

| [Previous: Chapter 019 - Read and Change CSS Styles](./019-read-and-change-css-styles.md) | [Course home](../README.md) | [Next: Chapter 021 - Traverse the DOM Tree](./021-traverse-the-dom-tree.md) |

## References

- [jQuery dimensions](https://api.jquery.com/category/dimensions/)
