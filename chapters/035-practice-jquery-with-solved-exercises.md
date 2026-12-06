# Chapter 035 - Practice jQuery with Solved Exercises

| [Previous: Chapter 034 - Check Understanding with a Solved Quiz](./034-check-understanding-with-a-solved-quiz.md) | [Course home](../README.md) | [Next: Chapter 036 - Follow a jQuery Learning Syllabus](./036-follow-a-jquery-learning-syllabus.md) |

**Section:** Practice and review  
**Prerequisites:** Core jQuery syntax, selectors, and event handling  
**Core idea:** Short exercises build fluency in selection, event handling, DOM updates, traversal, effects, and asynchronous requests. Each answer is included so practice remains self-contained.

## Example 1

~~~js
$("#notice").addClass("ready").text("Ready");
~~~

## Example 2

~~~js
$("#list").on("click", ".remove", function () {
  $(this).closest("li").remove();
});
~~~

## How to use this chapter

Attempt each prompt first. Then compare not only the final code but also why the selected method and event type fit the task.

- Try each prompt before looking at its solution.
- Run examples in a small page and inspect the browser console.
- Change the selector, data, or event to test your understanding.

## Common mistake

Copying the answer without running it hides missing markup, selector typos, and script-order issues. Type and test each solution.

## Quick questions with answers

1. **What method safely writes plain text?** .text(value).
2. **How do you target a newly added delete button?** Delegate an event from a stable parent with .on(event, childSelector, handler).
3. **What is a good next step after reading?** Type the example, predict its result, then modify one part and explain the difference.

## Exercises with solved answers

### Exercise 1

Write a handler that adds class active to #tab on click.

**Solution:**

~~~js
$("#tab").on("click", function () {
  $(this).addClass("active");
});
~~~

### Exercise 2

How can you confirm that you understood this topic instead of only recognizing its vocabulary?

**Solution:** Recreate one example without looking, run it, and explain why each selector and method is used.

### Exercise 3

What should you do if your result differs from your prediction?

**Solution:** Check the console, verify the HTML and selector, inspect the matched elements, and reduce the example until the mismatch is clear.

## Coding challenge: Use a GET request to load JSON items, render each title as a list item, and show an error message if it fails.

**Solved solution:**

~~~js
$.getJSON("/api/items")
  .done(function (items) {
    const $list = $("#items").empty();
    items.forEach(function (item) {
      $list.append($("<li>").text(item.title));
    });
  })
  .fail(function () {
    $("#status").text("Could not load items.");
  });
~~~

## Key takeaways

- Short exercises build fluency in selection, event handling, DOM updates, traversal, effects, and asynchronous requests. Each answer is included so practice remains self-contained.
- Practice by predicting, running, changing, and explaining examples.
- Use the solved material to verify your reasoning, not to skip the attempt.

| [Previous: Chapter 034 - Check Understanding with a Solved Quiz](./034-check-understanding-with-a-solved-quiz.md) | [Course home](../README.md) | [Next: Chapter 036 - Follow a jQuery Learning Syllabus](./036-follow-a-jquery-learning-syllabus.md) |
