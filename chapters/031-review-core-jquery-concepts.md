# Chapter 031 - Review Core jQuery Concepts

| [Previous: Chapter 030 - Filter and Refine Selections](./030-filter-and-refine-selections.md) | [Course home](../README.md) | [Next: Chapter 032 - Build Practical jQuery Examples](./032-build-practical-jquery-examples.md) |

**Section:** Practice and review  
**Prerequisites:** Core jQuery syntax, selectors, and event handling  
**Core idea:** A practical skills check connects selectors, values, events, DOM updates, effects, traversal, and request handling. Read each question, predict the result, then compare with the explanation.

## Example 1

~~~js
const $items = $("#list li").not(".done");
$("#remaining").text($items.length);
~~~

## Example 2

~~~js
$("#form").on("submit", function (event) {
  event.preventDefault();
  $("#message").text($("#name").val().trim());
});
~~~

## How to use this chapter

Review the distinction between jQuery collections and return values, getters and setters, direct and delegated events, safe text and HTML, and request success/failure states.

- Try each prompt before looking at its solution.
- Run examples in a small page and inspect the browser console.
- Change the selector, data, or event to test your understanding.

## Common mistake

Memorizing method names without understanding the selected elements or returned values makes debugging difficult. Trace each statement from selection to result.

## Quick questions with answers

1. **What does .val() without an argument do?** It reads the current value from the first matched form control.
2. **Why delegate a click handler from a stable list container?** The handler can work for matching child elements added later.
3. **What is a good next step after reading?** Type the example, predict its result, then modify one part and explain the difference.

## Exercises with solved answers

### Exercise 1

Predict the result of $('.row').length when there are four matching elements.

**Solution:**

It returns 4.

### Exercise 2

How can you confirm that you understood this topic instead of only recognizing its vocabulary?

**Solution:** Recreate one example without looking, run it, and explain why each selector and method is used.

### Exercise 3

What should you do if your result differs from your prediction?

**Solution:** Check the console, verify the HTML and selector, inspect the matched elements, and reduce the example until the mismatch is clear.

## Coding challenge: For a form, prevent navigation, display a trimmed name safely, and clear a status message on input.

**Solved solution:**

~~~js
$("#profile").on("submit", function (event) {
  event.preventDefault();
  const name = $("#name").val().trim();
  $("#output").text(name || "Please enter a name.");
});
$("#name").on("input", function () {
  $("#status").text("");
});
~~~

## Key takeaways

- A practical skills check connects selectors, values, events, DOM updates, effects, traversal, and request handling. Read each question, predict the result, then compare with the explanation.
- Practice by predicting, running, changing, and explaining examples.
- Use the solved material to verify your reasoning, not to skip the attempt.

| [Previous: Chapter 030 - Filter and Refine Selections](./030-filter-and-refine-selections.md) | [Course home](../README.md) | [Next: Chapter 032 - Build Practical jQuery Examples](./032-build-practical-jquery-examples.md) |

## References

- [jQuery Learning Center](https://learn.jquery.com/)
