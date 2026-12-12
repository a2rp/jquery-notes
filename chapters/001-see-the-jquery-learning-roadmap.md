# Chapter 001 - See the jQuery Learning Roadmap

| [Course home](../README.md) | Next: [Chapter 002 - Understand jQuery and Its Role](./002-understand-jquery-and-its-role.md) |

**Section:** Foundations, selectors, and events  
**Prerequisites:** Basic HTML, CSS selectors, and JavaScript variables/functions  
**Core idea:** jQuery is a JavaScript library that provides concise APIs for selecting elements, handling events, changing page content, creating effects, and making asynchronous requests.

## What jQuery helps you do

Imagine a page with a button and a message. Plain JavaScript can find the button, listen for a click, and change the message. jQuery offers a compact, consistent way to perform those jobs:

~~~js
$("#show-message").on("click", function () {
  $("#message").text("Hello from the page!");
});
~~~

The `$` function is the familiar shorthand for jQuery. A selector such as `"#show-message"` finds the element with that ID. `.on()` listens for an event, and `.text()` safely replaces text content.

jQuery is a library, not a replacement for HTML, CSS, or JavaScript. You still use HTML for structure, CSS for presentation, and JavaScript logic to define behavior.

## A tiny first page

For a local practice project, keep the library file and your script in the project. This example assumes the library file is saved at `assets/jquery.min.js`:

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>First jQuery interaction</title>
</head>
<body>
  <h1>Welcome</h1>
  <button id="greet-button" type="button">Show greeting</button>
  <p id="greeting" aria-live="polite">The greeting will appear here.</p>

  <script src="assets/jquery.min.js"></script>
  <script>
    $(function () {
      $("#greet-button").on("click", function () {
        $("#greeting").text("You clicked the button!");
      });
    });
  </script>
</body>
</html>
~~~

The first script loads jQuery. The second script uses it, so order matters. The ready callback `$(function () { ... })` waits until the document is ready before selecting elements. `aria-live="polite"` helps assistive technology announce the changed message.

## What the course will cover

The lessons build up in this order:

1. **Foundations:** what the library does, how to load it, and how its method-call syntax works.
2. **Selectors and events:** target elements and react to clicks, keyboard input, form submission, and other events.
3. **Effects:** show, hide, fade, slide, animate, stop, callbacks, and method chaining.
4. **DOM and CSS:** read and change content, attributes, classes, styles, and dimensions.
5. **Traversal:** move from an element to its ancestors, descendants, siblings, or a filtered subset.
6. **AJAX:** load server responses and make GET/POST requests without a full page reload.
7. **Compatibility and practice:** avoid `$` conflicts, review examples, solve exercises, and follow a study plan.
8. **Reference skills:** use compact method guides for selectors, events, effects, HTML, traversal, AJAX, miscellaneous utilities, and properties.

## When to use jQuery

jQuery can be useful in an existing project that already depends on it, or when a team wants its familiar helper APIs. Modern browsers also provide native APIs such as `querySelector`, `addEventListener`, `classList`, and `fetch`. For a new small project, compare the dependency cost with the convenience you need.

~~~js
// Native JavaScript equivalent of a small jQuery event handler
document.querySelector("#greet-button").addEventListener("click", () => {
  document.querySelector("#greeting").textContent = "You clicked the button!";
});
~~~

Learning jQuery still teaches transferable ideas: selectors, event handling, DOM updates, asynchronous requests, and safe separation of content from behavior.

## How to read jQuery code

A typical jQuery statement starts with a selection and continues with one or more methods:

~~~js
$(".notice")       // select matching elements
  .addClass("open") // change a class
  .text("Ready");   // update text
~~~

Many methods return the selected collection, allowing another method to be chained. Some methods instead return a value, such as `.text()` with no argument. The chapters will distinguish these cases.

## Quick questions with answers

1. **What is jQuery?** A JavaScript library that offers APIs for common page interactions and related tasks.
2. **What does `$` mean?** It is the usual shorthand function name for jQuery, unless another library or script has taken that name.
3. **Why load the library before your own jQuery code?** Your code calls methods provided by the library, so those methods must exist first.
4. **Does jQuery replace HTML and CSS?** No. It works with page structure and styles; it does not replace them.
5. **What does `$(function () { ... })` do?** It runs the callback when the document is ready for DOM interaction.

## Exercises with solved answers

### Exercise 1: identify each layer

For a button that changes a paragraph after a click, identify the role of HTML, CSS, and jQuery.

**Solution:** HTML creates the button and paragraph. CSS controls their appearance. jQuery listens for the click and changes the paragraph content.

### Exercise 2: fix the script order

The page loads `app.js` before `assets/jquery.min.js`, and `app.js` calls `$`. What should change?

**Solution:** Load `assets/jquery.min.js` before `app.js`:

~~~html
<script src="assets/jquery.min.js"></script>
<script src="app.js"></script>
~~~

### Exercise 3: pick a safe text update

Which method should display user-provided plain text: `.text()` or `.html()`?

**Solution:** Use `.text()` for plain text. It treats the value as text instead of interpreting it as markup.

## Coding challenge: add a character counter message

Create a textarea and a button. When clicked, show the number of characters currently typed. Include an accessible live message and use the ready callback.

**Solved solution:**

~~~html
<label for="journal">Journal entry</label>
<textarea id="journal" rows="4"></textarea>
<button id="count-button" type="button">Count characters</button>
<p id="count-result" aria-live="polite">No count yet.</p>

<script src="assets/jquery.min.js"></script>
<script>
  $(function () {
    $("#count-button").on("click", function () {
      const length = $("#journal").val().length;
      $("#count-result").text("Characters: " + length);
    });
  });
</script>
~~~

## Key takeaways

- jQuery is a library for common JavaScript tasks involving page elements, events, effects, and requests.
- `$()` selects elements or registers a document-ready callback.
- Load the library before scripts that use it.
- Use `.text()` to display untrusted plain text, and build keyboard-friendly interfaces.
- Native JavaScript provides alternatives; choose a dependency based on the project.

| [Course home](../README.md) | Next: [Chapter 002 - Understand jQuery and Its Role](./002-understand-jquery-and-its-role.md) |

## References

- [jQuery Learning Center](https://learn.jquery.com/)
