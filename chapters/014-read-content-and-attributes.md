# Chapter 014 - Read Content and Attributes

| [Previous: Chapter 013 - Chain jQuery Methods](./013-chain-jquery-methods.md) | [Course home](../README.md) | [Next: Chapter 015 - Update Content and Attributes](./015-update-content-and-attributes.md) |

**Section:** DOM and CSS  
**Prerequisites:** Basic jQuery selectors, methods, and HTML structure  
**Core idea:** jQuery getters read an element's current text, markup, form value, attribute, or property. Choose the getter that matches the kind of information you need.

## Example 1

~~~js
const heading = $("#title").text();
const markup = $("#summary").html();
const email = $("#email").val();
~~~

## Example 2

~~~js
const href = $("#home-link").attr("href");
const isChecked = $("#terms").prop("checked");
~~~

## Important details

Use .text() for readable text, .html() only when markup is intentionally needed, .val() for form-control values, .attr() for HTML attributes, and .prop() for live DOM properties such as checked or disabled.

- Check whether the method is reading state or changing it.
- Keep dynamic values separate from markup and presentation.
- Confirm that the selector targets only the component you intend to change.

## Common mistake

An input's current checked state can differ from its original checked attribute. For live state, read the property.

## Quick questions with answers

1. **Which getter reads a form control's current value?** .val().
2. **Which method reads the live checked state?** .prop('checked').
3. **What should you verify before updating the DOM?** That the selection is correct and the value is safe for the chosen setter.

## Exercises with solved answers

### Exercise 1

Read the current href from #docs-link and the displayed text from #status.

**Solution:**

~~~js
const href = $("#docs-link").attr("href");
const status = $("#status").text();
~~~

### Exercise 2

Why should user-provided values generally be set with a text/value method rather than injected as HTML?

**Solution:** Text/value setters do not interpret the value as markup, reducing injection risk and preserving the intended data/text distinction.

### Exercise 3

Name one way to debug an unexpected result.

**Solution:** Log the collection length, inspect the current value in the browser, and verify the selector and whether code runs after the element exists.

## Coding challenge: Read a checkbox, an input value, and a link destination, then show a safe plain-text summary in #summary.

**Solved solution:**

~~~js
const accepted = $("#accept").prop("checked");
const name = $("#name").val().trim();
const target = $("#profile-link").attr("href");
$("#summary").text((name || "Guest") + " | accepted: " + accepted + " | link: " + (target || "none"));
~~~

## Key takeaways

- jQuery getters read an element's current text, markup, form value, attribute, or property. Choose the getter that matches the kind of information you need.
- Choose the method that matches the DOM state you need to read or update.
- Prefer safe text insertion and reusable CSS classes over raw markup or scattered inline styles.

| [Previous: Chapter 013 - Chain jQuery Methods](./013-chain-jquery-methods.md) | [Course home](../README.md) | [Next: Chapter 015 - Update Content and Attributes](./015-update-content-and-attributes.md) |

## References

- [jQuery manipulation methods](https://api.jquery.com/category/manipulation/)
