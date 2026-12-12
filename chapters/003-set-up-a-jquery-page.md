# Chapter 003 - Set Up a jQuery Page

| Previous: [Chapter 002 - Understand jQuery and Its Role](./002-understand-jquery-and-its-role.md) | [Course home](../README.md) | Next: [Chapter 004 - Read jQuery Syntax](./004-read-jquery-syntax.md) |

**Section:** Foundations, selectors, and events  
**Prerequisites:** HTML files and script elements  
**Core idea:** A page must load the jQuery library before code that calls its APIs. Keep scripts in a predictable order and verify that the dependency loaded successfully.

## 1. Organize a tiny project

One simple folder layout is:

~~~text
jquery-practice/
├── index.html
├── js/
│   └── app.js
└── assets/
    └── jquery.min.js
~~~

`jquery.min.js` is the library file stored with your project. `app.js` contains your own code. Keeping them separate makes the page easier to debug and maintain.

## 2. Load scripts in dependency order

Place scripts near the end of the body so the elements exist by the time the code runs:

~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>jQuery setup</title>
</head>
<body>
  <h1 id="heading">Practice page</h1>
  <button id="change-heading" type="button">Change heading</button>

  <script src="assets/jquery.min.js"></script>
  <script src="js/app.js"></script>
</body>
</html>
~~~

The library script must come first. If `app.js` runs before the library, `$` may be undefined and the browser will report a `ReferenceError`.

~~~js
// js/app.js
$("#change-heading").on("click", function () {
  $("#heading").text("The setup works!");
});
~~~

## 3. Use the ready callback when needed

If your script is loaded in the document head without `defer`, wait for the DOM before selecting elements:

~~~html
<script src="assets/jquery.min.js"></script>
<script>
  $(function () {
    $("#heading").text("The page is ready");
  });
</script>
~~~

The callback runs after the document structure can be interacted with. It does not wait for every image or media file to finish loading. Use the browser's full load event only when your task actually depends on all resources.

## 4. Use `defer` with ordered scripts

You may also load scripts from the head with `defer`. Deferred scripts run after HTML parsing and preserve order:

~~~html
<head>
  <script defer src="assets/jquery.min.js"></script>
  <script defer src="js/app.js"></script>
</head>
~~~

Do not add `async` to both dependent scripts and expect a fixed order: async scripts execute when ready, so the app could run before the library.

## 5. Confirm the setup

Open the browser developer console and check for errors. You can also log the version in a development-only diagnostic:

~~~js
console.log("jQuery version:", $.fn.jquery);
~~~

If the value is undefined or an error occurs, inspect the script path, file name, network/file loading result, and order. Remove diagnostic output if it is not useful in production.

## Common setup mistakes

- A wrong relative path such as `jquery.min.js` when the file is inside `assets/`.
- Loading the app script before jQuery.
- Using `async` for scripts that depend on one another.
- Typing `$` while the page is in a mode where the shorthand was released for another library.
- Assuming the DOM-ready callback also means images have loaded.

## Quick questions with answers

1. **Which script comes first?** The jQuery library, then the application script that uses it.
2. **What does `defer` do?** It waits until HTML parsing is complete and preserves the order of deferred scripts.
3. **Why might `$("#heading")` return an empty collection?** The selector may be wrong, the element may be absent, or code may run too early.
4. **Does `$(function () {})` wait for images?** No, it waits for the DOM to be ready.

## Exercises with solved answers

### Exercise 1: correct the dependency order

Fix this page so `app.js` can use `$`:

~~~html
<script src="js/app.js"></script>
<script src="assets/jquery.min.js"></script>
~~~

**Solution:**

~~~html
<script src="assets/jquery.min.js"></script>
<script src="js/app.js"></script>
~~~

### Exercise 2: choose a loading strategy

Your scripts are in the document head and need the order jQuery, then app code. Which attribute is suitable?

**Solution:** Use `defer` on both scripts in the correct order, or place them before `</body>`. Do not use unordered async loading.

### Exercise 3: diagnose `$ is not defined`

Name two likely causes.

**Solution:** The library file path is wrong or the app script executes before the library loads.

## Coding challenge: create a working status button

Build a page with a button and an accessible status paragraph. Clicking the button should update the text. Use separate `app.js` and load the library first.

**Solved solution:**

~~~html
<p id="status" aria-live="polite">Waiting</p>
<button id="start" type="button">Start</button>
<script src="assets/jquery.min.js"></script>
<script src="js/app.js"></script>
~~~

~~~js
$(function () {
  $("#start").on("click", function () {
    $("#status").text("Started successfully");
  });
});
~~~

## Key takeaways

- Keep the library file path correct and load it before dependent code.
- Use DOM-ready or ordered deferred scripts when code may run before the body is parsed.
- Inspect console and network errors before changing working code at random.

| Previous: [Chapter 002 - Understand jQuery and Its Role](./002-understand-jquery-and-its-role.md) | [Course home](../README.md) | Next: [Chapter 004 - Read jQuery Syntax](./004-read-jquery-syntax.md) |

## References

- [jQuery Learning Center: Getting Started](https://learn.jquery.com/about-jquery/how-jquery-works/)
