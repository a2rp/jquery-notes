# Chapter 042 - HTML and DOM Methods Quick Reference

| [Previous: Chapter 041 - Effects Methods Quick Reference](./041-effects-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 043 - Traversal Methods Quick Reference](./043-traversal-methods-quick-reference.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** DOM methods read and update text, markup, values, attributes, properties, classes, styles, and element placement. Select setters that preserve the difference between data and markup.

## Example 1

~~~js
$("#label").text("Account");
$("#field").val("sample");
$("#check").prop("checked", true);
~~~

## Example 2

~~~js
const $item = $("<li>").text(userProvidedTitle);
$("#list").append($item);
~~~

## Methods at a glance

Read/write families include text/html, val, attr/prop, add/remove/toggleClass, css, append/prepend/before/after, and remove/empty/detach. Use text for plain/untrusted content and prop for live boolean DOM state.

## Common mistake

Do not place untrusted strings into .html() or concatenate them into markup. Do not confuse a boolean HTML attribute with a live DOM property.

## Quick questions with answers

1. **Which method should display untrusted plain text?** .text().
2. **Which method should set a checkbox's current checked state?** .prop('checked', true).
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Clear the children of #results but keep the container.

**Solution:**

~~~js
$("#results").empty();
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Build and append a list row containing a safe title and a Remove button.

**Solved solution:**

~~~js
const $row = $("<li>");
$row.append($("<span>").text(userProvidedTitle));
$row.append($("<button>", {
  type: "button", class: "remove", text: "Remove"
}));
$("#items").append($row);
~~~

## Key takeaways

- DOM methods read and update text, markup, values, attributes, properties, classes, styles, and element placement. Select setters that preserve the difference between data and markup.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 041 - Effects Methods Quick Reference](./041-effects-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 043 - Traversal Methods Quick Reference](./043-traversal-methods-quick-reference.md) |

## References

- [jQuery manipulation](https://api.jquery.com/category/manipulation/)
