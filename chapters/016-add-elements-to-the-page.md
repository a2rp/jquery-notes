# Chapter 016 - Add Elements to the Page

| [Previous: Chapter 015 - Update Content and Attributes](./015-update-content-and-attributes.md) | [Course home](../README.md) | [Next: Chapter 017 - Remove and Empty Elements](./017-remove-and-empty-elements.md) |

**Section:** DOM and CSS  
**Prerequisites:** Basic jQuery selectors, methods, and HTML structure  
**Core idea:** Use insertion methods such as .append(), .prepend(), .before(), and .after() to add nodes relative to an existing element. Construct user-provided text as text, not HTML.

## Example 1

~~~js
$("#items").append("<li>Last item</li>");
$("#items").prepend("<li>First item</li>");
~~~

## Example 2

~~~js
const $row = $("<li>");
$row.text("A safely created row");
$("#items").append($row);
~~~

## Important details

.append() inserts inside at the end, .prepend() inside at the start, .before() outside before, and .after() outside after. For dynamic text, create an element and set .text() before inserting it.

- Check whether the method is reading state or changing it.
- Keep dynamic values separate from markup and presentation.
- Confirm that the selector targets only the component you intend to change.

## Common mistake

Concatenating user text into an HTML string can create cross-site scripting vulnerabilities. Build elements and assign untrusted values with .text().

## Quick questions with answers

1. **Where does .append(node) place a node?** Inside the selected element, after its existing children.
2. **How should user-entered text be inserted?** Create the element and set its text with .text(value) before appending it.
3. **What should you verify before updating the DOM?** That the selection is correct and the value is safe for the chosen setter.

## Exercises with solved answers

### Exercise 1

Create a paragraph containing the plain text from #draft and append it to #feed.

**Solution:**

~~~js
const $paragraph = $("<p>").text($("#draft").val());
$("#feed").append($paragraph);
~~~

### Exercise 2

Why should user-provided values generally be set with a text/value method rather than injected as HTML?

**Solution:** Text/value setters do not interpret the value as markup, reducing injection risk and preserving the intended data/text distinction.

### Exercise 3

Name one way to debug an unexpected result.

**Solution:** Log the collection length, inspect the current value in the browser, and verify the selector and whether code runs after the element exists.

## Coding challenge: Add a new task list item using #task-name. Ignore blank names and add the task with a Delete button.

**Solved solution:**

~~~js
$("#add-task").on("click", function () {
  const value = $("#task-name").val().trim();
  if (!value) return;
  const $item = $("<li>");
  const $label = $("<span>").text(value);
  const $button = $("<button>", { type: "button", class: "delete-task", text: "Delete" });
  $item.append($label, " ", $button);
  $("#tasks").append($item);
});
~~~

## Key takeaways

- Use insertion methods such as .append(), .prepend(), .before(), and .after() to add nodes relative to an existing element. Construct user-provided text as text, not HTML.
- Choose the method that matches the DOM state you need to read or update.
- Prefer safe text insertion and reusable CSS classes over raw markup or scattered inline styles.

| [Previous: Chapter 015 - Update Content and Attributes](./015-update-content-and-attributes.md) | [Course home](../README.md) | [Next: Chapter 017 - Remove and Empty Elements](./017-remove-and-empty-elements.md) |

## References

- [jQuery DOM insertion methods](https://api.jquery.com/category/manipulation/dom-insertion-inside/)
