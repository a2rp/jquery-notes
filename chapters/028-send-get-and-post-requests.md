# Chapter 028 - Send GET and POST Requests

| [Previous: Chapter 027 - Load Server Content](./027-load-server-content.md) | [Course home](../README.md) | [Next: Chapter 029 - Avoid Dollar Sign Name Conflicts](./029-avoid-dollar-sign-name-conflicts.md) |

**Section:** AJAX and compatibility  
**Prerequisites:** Selectors, event handlers, and basic JavaScript functions  
**Core idea:** GET requests retrieve data and commonly encode parameters in the URL. POST requests send data for server-side processing. Use the method that matches the endpoint contract and handle the response.

## Example 1

~~~js
$.get("/api/search", { q: $("#query").val() })
  .done(function (results) {
    $("#count").text(results.length + " results");
  })
  .fail(function () {
    $("#count").text("Search failed");
  });
~~~

## Example 2

~~~js
$.post("/api/feedback", {
  message: $("#feedback").val()
}).done(function (result) {
  $("#feedback-status").text(result.message);
});
~~~

## Important details

GET should not be used for actions that change server state. POST does not automatically make data secret; use TLS and validate/authorize requests on the server. Applications may also need a CSRF defense depending on their authentication design.

- Keep request code separate from rendering code when the flow grows.
- Show a pending state and handle failures so the page does not appear frozen.
- Use safe text insertion and let the server validate and authorize every request.

## Common mistake

Never trust client-side validation or assume a successful HTTP response means the application action is authorized. The server owns validation and permission checks.

## Quick questions with answers

1. **Which method is conventionally used to retrieve a resource?** GET.
2. **Does POST automatically encrypt submitted fields?** No. Transport encryption requires HTTPS/TLS.
3. **Should a request failure be ignored?** No. Provide a useful user-facing status and log suitable diagnostic information without secrets.

## Exercises with solved answers

### Exercise 1

Send the selected filter value as a GET parameter to /api/items.

**Solution:**

~~~js
$.get("/api/items", { filter: $("#filter").val() });
~~~

### Exercise 2

Why should dynamic response text normally be inserted with .text()?

**Solution:** It keeps the value as text instead of interpreting it as markup or executable content.

### Exercise 3

Name two states a request-driven interface should communicate.

**Solution:** A pending/loading state and a success or failure outcome.

## Coding challenge: Submit a feedback form with POST, disable duplicate submissions while it is pending, then show either success or failure.

**Solved solution:**

~~~js
$("#feedback-form").on("submit", function (event) {
  event.preventDefault();
  const $button = $(this).find(":submit").prop("disabled", true);
  $.post("/api/feedback", { message: $("#feedback").val() })
    .done(function (data) {
      $("#feedback-status").text(data.message || "Feedback sent.");
    })
    .fail(function () {
      $("#feedback-status").text("Could not send feedback.");
    })
    .always(function () {
      $button.prop("disabled", false);
    });
});
~~~

## Key takeaways

- GET requests retrieve data and commonly encode parameters in the URL. POST requests send data for server-side processing. Use the method that matches the endpoint contract and handle the response.
- Make asynchronous state visible and handle both successful and failed requests.
- Treat server data and user input as data, not trusted markup.

| [Previous: Chapter 027 - Load Server Content](./027-load-server-content.md) | [Course home](../README.md) | [Next: Chapter 029 - Avoid Dollar Sign Name Conflicts](./029-avoid-dollar-sign-name-conflicts.md) |

## References

- [jQuery get and post](https://api.jquery.com/category/ajax/shorthand-methods/)
