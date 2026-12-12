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

Show the number of `.notice` elements.

**Solution:**

~~~js
const noticeCount = $(".notice").length;
~~~

### Exercise 3

Set `#status` to `Saved` and add class `success`.

**Solution:**

~~~js
$("#status").text("Saved").addClass("success");
~~~

### Exercise 4

Read the current value of `#email` and trim surrounding whitespace.

**Solution:**

~~~js
const email = $("#email").val().trim();
~~~

### Exercise 5

Use delegation so a future `.remove-row` button removes its containing row.

**Solution:**

~~~js
$("#table-body").on("click", ".remove-row", function () {
  $(this).closest("tr").remove();
});
~~~

### Exercise 6

When `#query` changes, show only list items whose text contains the query, without case sensitivity.

**Solution:**

~~~js
$("#query").on("input", function () {
  const query = $(this).val().toLowerCase();
  $("#items li").each(function () {
    $(this).toggle($(this).text().toLowerCase().includes(query));
  });
});
~~~

### Exercise 7

After a fade-out completes, remove `#toast` from the document.

**Solution:**

~~~js
$("#toast").fadeOut(200, function () {
  $(this).remove();
});
~~~

### Exercise 8

Load JSON from `/api/profile`, show its display name as text, and show an error if the request fails.

**Solution:**

~~~js
$.getJSON("/api/profile")
  .done(function (profile) {
    $("#display-name").text(profile.displayName);
  })
  .fail(function () {
    $("#status").text("Profile could not be loaded.");
  });
~~~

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

## References

- [jQuery Learning Center](https://learn.jquery.com/)
