# Chapter 029 - Avoid Dollar Sign Name Conflicts

| [Previous: Chapter 028 - Send GET and POST Requests](./028-send-get-and-post-requests.md) | [Course home](../README.md) | [Next: Chapter 030 - Filter and Refine Selections](./030-filter-and-refine-selections.md) |

**Section:** AJAX and compatibility  
**Prerequisites:** Selectors, event handlers, and basic JavaScript functions  
**Core idea:** The dollar sign is a shared global name. jQuery's .noConflict() releases $ so another library or existing code can use it; your code can use the jQuery name or a scoped alias.

## Example 1

~~~js
jQuery.noConflict();
jQuery(function ($) {
  $("#message").text("Scoped dollar alias");
});
~~~

## Example 2

~~~js
const jq = jQuery.noConflict();
jq("#panel").addClass("ready");
~~~

## Important details

In the ready callback form, the callback parameter receives jQuery, so $ is safe only inside that function's scope. If deep no-conflict mode is used, the global jQuery name is also released; save the returned reference first.

- Keep request code separate from rendering code when the flow grows.
- Show a pending state and handle failures so the page does not appear frozen.
- Use safe text insertion and let the server validate and authorize every request.

## Common mistake

Calling noConflict() does not mean jQuery has been removed. It only releases global aliases according to the chosen mode.

## Quick questions with answers

1. **What does jQuery.noConflict() release by default?** The global $ alias, while leaving the jQuery name available.
2. **How can $ be used safely in one callback after noConflict()?** Pass it as the callback parameter: jQuery(function ($) { ... }).
3. **Should a request failure be ignored?** No. Provide a useful user-facing status and log suitable diagnostic information without secrets.

## Exercises with solved answers

### Exercise 1

Store the return value from noConflict() in variable jq and select #app with it.

**Solution:**

~~~js
const jq = jQuery.noConflict();
jq("#app");
~~~

### Exercise 2

Why should dynamic response text normally be inserted with .text()?

**Solution:** It keeps the value as text instead of interpreting it as markup or executable content.

### Exercise 3

Name two states a request-driven interface should communicate.

**Solution:** A pending/loading state and a success or failure outcome.

## Coding challenge: Use noConflict and write a document-ready callback that adds class initialized to #app without relying on a global $.

**Solved solution:**

~~~js
jQuery.noConflict();
jQuery(function ($) {
  $("#app").addClass("initialized");
});
~~~

## Key takeaways

- The dollar sign is a shared global name. jQuery's .noConflict() releases $ so another library or existing code can use it; your code can use the jQuery name or a scoped alias.
- Make asynchronous state visible and handle both successful and failed requests.
- Treat server data and user input as data, not trusted markup.

| [Previous: Chapter 028 - Send GET and POST Requests](./028-send-get-and-post-requests.md) | [Course home](../README.md) | [Next: Chapter 030 - Filter and Refine Selections](./030-filter-and-refine-selections.md) |

## References

- [jQuery noConflict](https://api.jquery.com/jQuery.noConflict/)
