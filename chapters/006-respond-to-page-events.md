# Chapter 006 - Respond to Page Events

| Previous: [Chapter 005 - Select Page Elements](./005-select-page-elements.md) | [Course home](../README.md) | Next: [Chapter 007 - Show and Hide Content](./007-show-and-hide-content.md) |

**Section:** Foundations, selectors, and events  
**Prerequisites:** Selectors, functions, and basic event concepts  
**Core idea:** Event handlers run in response to user or browser actions. Use `.on()` to register them, provide a callback, and use the event object when you need details or need to prevent a default action.

## 1. Handle a click

~~~html
<button id="like-button" type="button">Like</button>
<p id="like-count" aria-live="polite">0 likes</p>
~~~

~~~js
let likes = 0;

$("#like-button").on("click", function () {
  likes += 1;
  $("#like-count").text(`${likes} likes`);
});
~~~

`.on("click", handler)` attaches a handler to the selected elements. Use real `<button>` elements for actions so keyboard behavior is built in.

## 2. Respond to common events

~~~js
$("#search").on("input", function () {
  $("#search-preview").text($(this).val());
});

$("#contact-form").on("submit", function (event) {
  event.preventDefault();
  $("#form-message").text("Form is ready to process.");
});

$("#menu-button").on("mouseenter", function () {
  $("#menu-hint").text("Menu is ready");
});
~~~

Use `input` for live form-value changes and `submit` for form submission. Hover-only interaction excludes touch users and many keyboard users, so provide an equivalent click or focus behavior when hover matters.

## 3. Read the event object

The event object includes useful information:

~~~js
$(".choice").on("click", function (event) {
  console.log("event type:", event.type);
  console.log("clicked element:", event.currentTarget);
  console.log("mouse button:", event.button);
});
~~~

Inside a handler, `event.currentTarget` is the element whose handler is currently running. `event.target` is the deepest element where the event began, which can differ when the clicked content is nested.

## 4. Prevent a browser default action

Some events have default behavior. A form submission may navigate or reload the page. Prevent it when JavaScript will handle the form:

~~~js
$("#lookup-form").on("submit", function (event) {
  event.preventDefault();
  const query = $("#query").val().trim();
  $("#result").text(query ? `Searching for ${query}` : "Enter a search term.");
});
~~~

Do not prevent defaults without a reason. For example, a normal link should usually navigate when clicked.

## 5. Event delegation for future elements

Direct binding works for elements that exist when the handler is attached. If a list item is added later, delegate from a stable ancestor:

~~~js
$("#task-list").on("click", ".delete-task", function () {
  $(this).closest("li").remove();
});
~~~

Now the handler on `#task-list` can respond to clicks on `.delete-task` buttons added afterward. The selector is checked as the event bubbles through the ancestor.

~~~js
$("#add-task").on("click", function () {
  $("#task-list").append(
    '<li>New task <button class="delete-task" type="button">Delete</button></li>'
  );
});
~~~

For user-provided text, do not concatenate raw values into an HTML string. Create nodes or insert text using `.text()` so input is not interpreted as markup.

## 6. Remove a handler when appropriate

Give a handler a function reference if it must later be removed:

~~~js
function announceReady() {
  console.log("Ready");
}

$("#start").on("click", announceReady);
$("#start").off("click", announceReady);
~~~

Calling `.off("click")` without a function removes all click handlers from that selection, which may unintentionally break other code. Namespaced events can help larger components manage their own handlers.

## Quick questions with answers

1. **Which method registers an event handler?** `.on()`.
2. **How do you stop a form from performing its default submission?** Call `event.preventDefault()` inside the submit handler.
3. **What is event delegation useful for?** Handling events from matching descendants that may be added later.
4. **Why prefer a button over a clickable `<div>`?** A button is keyboard-operable and exposes the correct semantic role by default.

## Exercises with solved answers

### Exercise 1: update a message on input

As the user types into `#name`, show the current value in `#preview`.

**Solution:**

~~~js
$("#name").on("input", function () {
  $("#preview").text($(this).val());
});
~~~

### Exercise 2: handle form submission

Prevent default submission of `#signup` and show `Submitted` in `#status`.

**Solution:**

~~~js
$("#signup").on("submit", function (event) {
  event.preventDefault();
  $("#status").text("Submitted");
});
~~~

### Exercise 3: support future delete buttons

Use delegation so clicks on future `.remove-row` buttons delete their containing table row.

**Solution:**

~~~js
$("#results").on("click", ".remove-row", function () {
  $(this).closest("tr").remove();
});
~~~

## Coding challenge: create a delegated task list

Add a task when `#add-task` is clicked. Each task has a delete button. Use delegated click handling so all current and future tasks can be removed. Assume the text field is `#task-name`.

**Solved solution:**

~~~js
$("#add-task").on("click", function () {
  const taskName = $("#task-name").val().trim();
  if (!taskName) return;

  const $item = $("<li>");
  const $label = $("<span>").text(taskName);
  const $remove = $("<button>", {
    type: "button",
    class: "delete-task",
    text: "Delete"
  });

  $item.append($label, " ", $remove);
  $("#task-list").append($item);
  $("#task-name").val("").trigger("focus");
});

$("#task-list").on("click", ".delete-task", function () {
  $(this).closest("li").remove();
});
~~~

Creating elements and setting text separately avoids treating the task name as HTML.

## Key takeaways

- Use `.on()` to attach event handlers and the event object to inspect or control an event.
- Prevent default browser behavior only when your code intentionally replaces it.
- Delegate from a stable parent for elements that are created later.
- Prefer semantic, keyboard-operable controls and handle user input as text.

| Previous: [Chapter 005 - Select Page Elements](./005-select-page-elements.md) | [Course home](../README.md) | Next: [Chapter 007 - Show and Hide Content](./007-show-and-hide-content.md) |

## References

- [jQuery event methods](https://api.jquery.com/category/events/)
