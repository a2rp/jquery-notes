# Chapter 027 - Load Server Content

| [Previous: Chapter 026 - Understand AJAX Requests](./026-understand-ajax-requests.md) | [Course home](../README.md) | [Next: Chapter 028 - Send GET and POST Requests](./028-send-get-and-post-requests.md) |

**Section:** AJAX and compatibility  
**Prerequisites:** Selectors, event handlers, and basic JavaScript functions  
**Core idea:** The .load() method requests a resource and places the response into selected elements. It is convenient for small HTML fragments when the server returns trusted, purpose-built markup.

## Example 1

~~~js
$("#help-panel").load("/fragments/help.html");
~~~

## Example 2

~~~js
$("#preview").load("/pages/catalog.html #catalog-preview", function (response, status) {
  if (status === "error") {
    $("#load-status").text("Preview could not be loaded.");
  }
});
~~~

## Important details

The optional selector after a space can extract a portion of the returned document. A callback can inspect response text, status, and the request object. Use JSON and build text nodes when data is untrusted or needs structured handling.

- Keep request code separate from rendering code when the flow grows.
- Show a pending state and handle failures so the page does not appear frozen.
- Use safe text insertion and let the server validate and authorize every request.

## Common mistake

Do not insert arbitrary untrusted server HTML into the page. HTML fragments can contain unsafe markup; sanitize or return data and render it safely.

## Quick questions with answers

1. **What does .load() do?** It requests a resource and inserts the response into the selected element(s).
2. **How can you detect an unsuccessful load?** Use the .load() callback and check whether status is error.
3. **Should a request failure be ignored?** No. Provide a useful user-facing status and log suitable diagnostic information without secrets.

## Exercises with solved answers

### Exercise 1

Load /fragments/tip.html into #tip-box and show Failed in #tip-status on error.

**Solution:**

~~~js
$("#tip-box").load("/fragments/tip.html", function (response, status) {
  if (status === "error") $("#tip-status").text("Failed");
});
~~~

### Exercise 2

Why should dynamic response text normally be inserted with .text()?

**Solution:** It keeps the value as text instead of interpreting it as markup or executable content.

### Exercise 3

Name two states a request-driven interface should communicate.

**Solution:** A pending/loading state and a success or failure outcome.

## Coding challenge: Add a Load details button that loads a fragment into #details and reports Loading, Loaded, or an error.

**Solved solution:**

~~~js
$("#load-details").on("click", function () {
  $("#details-status").text("Loading…");
  $("#details").load("/fragments/details.html", function (response, status) {
    $("#details-status").text(
      status === "success" ? "Loaded" : "Details could not be loaded."
    );
  });
});
~~~

## Key takeaways

- The .load() method requests a resource and places the response into selected elements. It is convenient for small HTML fragments when the server returns trusted, purpose-built markup.
- Make asynchronous state visible and handle both successful and failed requests.
- Treat server data and user input as data, not trusted markup.

| [Previous: Chapter 026 - Understand AJAX Requests](./026-understand-ajax-requests.md) | [Course home](../README.md) | [Next: Chapter 028 - Send GET and POST Requests](./028-send-get-and-post-requests.md) |

## References

- [jQuery load](https://api.jquery.com/load/)
