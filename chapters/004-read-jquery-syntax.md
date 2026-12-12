# Chapter 004 - Read jQuery Syntax

| Previous: [Chapter 003 - Set Up a jQuery Page](./003-set-up-a-jquery-page.md) | [Course home](../README.md) | Next: [Chapter 005 - Select Page Elements](./005-select-page-elements.md) |

**Section:** Foundations, selectors, and events  
**Prerequisites:** jQuery loaded before your script  
**Core idea:** Most jQuery code selects an element collection and calls a method on it. Methods may read a value, set a value, register behavior, or return the collection for chaining.

## The basic shape

~~~js
$(selector).action();
~~~

- `$` calls the jQuery function.
- `selector` identifies elements to work with.
- `action()` is a method that operates on the selection.

For example:

~~~js
$("p").hide();
~~~

This selects all paragraph elements and hides each one.

## Select with CSS selector syntax

~~~js
$("#main-title");          // ID selector
$(".warning");             // class selector
$("article p");            // paragraphs inside articles
$("input[name='email']");  // attribute selector
~~~

Selectors are strings. Put CSS selector text inside quotes. The selector is evaluated when the jQuery function runs, so wait until the matching elements exist.

## Methods can read or set

Some methods use arguments to set a value and no argument to read it:

~~~js
const currentText = $("#message").text();
$("#message").text("Saved");

const currentValue = $("#email").val();
$("#email").val("learner@example.test");
~~~

The element's current value comes from the live DOM state. For example, `.val()` on an input reads what the user typed, not just its original HTML attribute.

## Callbacks and `this`

Event methods accept a callback function:

~~~js
$(".remove-button").on("click", function (event) {
  console.log("clicked:", this);
  $(this).closest("li").remove();
});
~~~

In this traditional function callback, `this` refers to the DOM element that triggered the handler. `$(this)` wraps that element so jQuery methods can operate on it. The `event` object contains information about the event.

## Chaining and return values

Many setter methods return the same jQuery collection:

~~~js
$("#message")
  .text("Saved")
  .addClass("success");
~~~

Some methods return a different kind of value. For example, `.text()` with no argument returns text rather than the collection, so this is incorrect:

~~~js
// Incorrect: .text() returns a string, so addClass is not available on it.
$("#message").text().addClass("success");
~~~

Separate the read from the chain:

~~~js
const message = $("#message").text();
$("#message").addClass("success");
~~~

## Ready syntax

~~~js
$(function () {
  $("#message").text("DOM ready");
});
~~~

This is a short document-ready form. It is useful when script placement does not already guarantee that the DOM elements exist.

## Quick questions with answers

1. **What is inside `$(...)` in a selection?** A CSS selector string, DOM element, or another supported input.
2. **What does `.val()` usually read?** The current value of a form control.
3. **Why can `$(this)` be useful in an event callback?** It wraps the event's DOM element as a jQuery collection.
4. **Can every jQuery method be chained?** No. A getter may return a string or another value instead of the collection.

## Exercises with solved answers

### Exercise 1: read a field

Read the current value from the input with ID `search`.

**Solution:**

~~~js
const searchText = $("#search").val();
~~~

### Exercise 2: set and style a message

Set `#result` to `Complete` and add class `done`.

**Solution:**

~~~js
$("#result").text("Complete").addClass("done");
~~~

### Exercise 3: correct the getter chain

Fix `$("#result").text().addClass("done")`.

**Solution:**

~~~js
const resultText = $("#result").text();
$("#result").addClass("done");
~~~

## Coding challenge: summarize form values

Given inputs `#first-name` and `#last-name` and paragraph `#summary`, create a button handler that combines their current values into the summary.

**Solved solution:**

~~~js
$("#make-summary").on("click", function () {
  const first = $("#first-name").val().trim();
  const last = $("#last-name").val().trim();
  $("#summary").text(`${first} ${last}`.trim());
});
~~~

Using `.text()` keeps the values as text. For a production form, validate that required values are present and show a helpful message when they are not.

## Key takeaways

- jQuery commonly follows a select-then-act pattern.
- Getters read values; setters change page state.
- Event callbacks can use `this` to refer to the element that triggered the event.
- Chain only methods that return the jQuery collection.

| Previous: [Chapter 003 - Set Up a jQuery Page](./003-set-up-a-jquery-page.md) | [Course home](../README.md) | Next: [Chapter 005 - Select Page Elements](./005-select-page-elements.md) |

## References

- [jQuery API documentation](https://api.jquery.com/)
