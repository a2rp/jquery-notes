# Chapter 015 - Update Content and Attributes

| [Previous: Chapter 014 - Read Content and Attributes](./014-read-content-and-attributes.md) | [Course home](../README.md) | [Next: Chapter 016 - Add Elements to the Page](./016-add-elements-to-the-page.md) |

**Section:** DOM and CSS  
**Prerequisites:** Basic jQuery selectors, methods, and HTML structure  
**Core idea:** Setters update text, markup, form values, attributes, and properties. Use text setters for untrusted content, and distinguish an HTML attribute from a live DOM property.

## Example 1

~~~js
$("#status").text("Saved");
$("#description").html("<strong>Ready</strong>");
$("#search").val("jQuery");
~~~

## Example 2

~~~js
$("#external-link").attr("href", "/help");
$("#subscribe").prop("disabled", true);
~~~

## Important details

Only use .html() with trusted, intentional markup. Never inject an untrusted string as HTML. Boolean state such as checked and disabled is best set with .prop().

- Check whether the method is reading state or changing it.
- Keep dynamic values separate from markup and presentation.
- Confirm that the selector targets only the component you intend to change.

## Common mistake

Using .attr('checked', false) is not a dependable way to update a checkbox's current state; use .prop('checked', false).

## Quick questions with answers

1. **Which setter treats the supplied value as plain text?** .text(value).
2. **How do you disable a button as a live DOM state?** .prop('disabled', true).
3. **What should you verify before updating the DOM?** That the selection is correct and the value is safe for the chosen setter.

## Exercises with solved answers

### Exercise 1

Put the message Done into #status and clear the value in #search.

**Solution:**

~~~js
$("#status").text("Done");
$("#search").val("");
~~~

### Exercise 2

Why should user-provided values generally be set with a text/value method rather than injected as HTML?

**Solution:** Text/value setters do not interpret the value as markup, reducing injection risk and preserving the intended data/text distinction.

### Exercise 3

Name one way to debug an unexpected result.

**Solution:** Log the collection length, inspect the current value in the browser, and verify the selector and whether code runs after the element exists.

## Coding challenge: On submit, safely show the entered display name, mark the form as submitted, and disable the submit button.

**Solved solution:**

~~~js
$("#profile-form").on("submit", function (event) {
  event.preventDefault();
  const displayName = $("#display-name").val().trim();
  $("#result").text(displayName || "Name not provided");
  $("#profile-form").attr("data-state", "submitted");
  $(this).find(":submit").prop("disabled", true);
});
~~~

## Key takeaways

- Setters update text, markup, form values, attributes, and properties. Use text setters for untrusted content, and distinguish an HTML attribute from a live DOM property.
- Choose the method that matches the DOM state you need to read or update.
- Prefer safe text insertion and reusable CSS classes over raw markup or scattered inline styles.

| [Previous: Chapter 014 - Read Content and Attributes](./014-read-content-and-attributes.md) | [Course home](../README.md) | [Next: Chapter 016 - Add Elements to the Page](./016-add-elements-to-the-page.md) |

## References

- [jQuery manipulation methods](https://api.jquery.com/category/manipulation/)
