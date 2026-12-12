# Chapter 026 - Understand AJAX Requests

| [Previous: Chapter 025 - Filter Traversal Results](./025-filter-traversal-results.md) | [Course home](../README.md) | [Next: Chapter 027 - Load Server Content](./027-load-server-content.md) |

**Section:** AJAX and compatibility  
**Prerequisites:** Selectors, event handlers, and basic JavaScript functions  
**Core idea:** AJAX lets a page request server data and update part of the interface without a full navigation. The response can be text, HTML, or structured data such as JSON.

## Example 1

~~~js
$.ajax({
  url: "/api/status",
  method: "GET",
  dataType: "json"
}).done(function (data) {
  $("#status").text(data.message);
}).fail(function () {
  $("#status").text("Could not load status.");
});
~~~

## Example 2

~~~js
$.get("/api/products", { category: "books" })
  .done(function (items) {
    console.log(items);
  });
~~~

## Important details

A request has a URL, method, optional data, and response handling. It is asynchronous: code after starting the request continues before the response arrives. The browser enforces same-origin rules unless the server permits cross-origin access.

- Keep request code separate from rendering code when the flow grows.
- Show a pending state and handle failures so the page does not appear frozen.
- Use safe text insertion and let the server validate and authorize every request.

## Common mistake

Opening an HTML file directly with file:// does not provide a real HTTP endpoint. Test AJAX with a development server and handle both success and failure.

## Quick questions with answers

1. **Does an asynchronous request block the whole page until the response arrives?** No. The browser can continue handling the page while the request is pending.
2. **What format is common for API responses?** JSON.
3. **Should a request failure be ignored?** No. Provide a useful user-facing status and log suitable diagnostic information without secrets.

## Exercises with solved answers

### Exercise 1

Request /api/summary as JSON and display its title in #summary-title.

**Solution:**

~~~js
$.ajax({ url: "/api/summary", dataType: "json" })
  .done(function (data) {
    $("#summary-title").text(data.title);
  });
~~~

### Exercise 2

Why should dynamic response text normally be inserted with .text()?

**Solution:** It keeps the value as text instead of interpreting it as markup or executable content.

### Exercise 3

Name two states a request-driven interface should communicate.

**Solution:** A pending/loading state and a success or failure outcome.

## Coding challenge: Load a list of records from /api/tasks, show a loading state, render their titles safely, and show a useful error on failure.

**Solved solution:**

~~~js
$("#task-status").text("Loading tasks…");
$.ajax({ url: "/api/tasks", dataType: "json" })
  .done(function (tasks) {
    const $list = $("#task-list").empty();
    tasks.forEach(function (task) {
      $list.append($("<li>").text(task.title));
    });
    $("#task-status").text(tasks.length + " tasks loaded.");
  })
  .fail(function () {
    $("#task-status").text("Tasks could not be loaded. Try again.");
  });
~~~

## Key takeaways

- AJAX lets a page request server data and update part of the interface without a full navigation. The response can be text, HTML, or structured data such as JSON.
- Make asynchronous state visible and handle both successful and failed requests.
- Treat server data and user input as data, not trusted markup.

| [Previous: Chapter 025 - Filter Traversal Results](./025-filter-traversal-results.md) | [Course home](../README.md) | [Next: Chapter 027 - Load Server Content](./027-load-server-content.md) |

## References

- [jQuery Ajax](https://api.jquery.com/category/ajax/)
