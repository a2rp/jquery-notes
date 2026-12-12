# Chapter 053 - Configure and Diagnose AJAX Requests

| [Previous: Chapter 052 - Work with Forms and Serialized Data](./052-work-with-forms-and-serialized-data.md) | [Course home](../README.md) | [Next: Chapter 054 - Coordinate Asynchronous Work](./054-coordinate-asynchronous-work.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 026-028, 044, and 052  
**Core idea:** `$.ajax()` gives control over the HTTP method, request data, response type, headers, timeouts, and callbacks. Make each request explicit and handle both its success and failure paths.

## Configure a request

~~~js
$.ajax({
  url: "/api/orders",
  method: "GET",
  data: { status: "open", page: 1 },
  dataType: "json",
  timeout: 8000,
  headers: { Accept: "application/json" }
})
  .done(renderOrders)
  .fail(showRequestError);
~~~

Important settings:

- `url`: endpoint to request.
- `method`: HTTP method, such as `GET`, `POST`, `PUT`, or `DELETE` when the server supports it.
- `data`: values to send; object values are URL-encoded by default.
- `dataType`: expected response format, such as `json`, `html`, `text`, or `xml`.
- `contentType`: format of a request body; default form encoding is not JSON.
- `processData`: whether jQuery should encode object data; set `false` for `FormData` or a prepared body.
- `timeout`: maximum wait in milliseconds before the request fails.
- `headers`: additional request headers.
- `beforeSend`: callback before sending; returning `false` cancels the request.
- `statusCode`: handlers for particular HTTP status codes.

To send JSON, encode the body and set its content type explicitly:

~~~js
$.ajax({
  url: "/api/preferences",
  method: "PUT",
  contentType: "application/json; charset=UTF-8",
  dataType: "json",
  data: JSON.stringify({ theme: "dark" })
});
~~~

## Understand jqXHR

`$.ajax()` returns a jqXHR object. It supports `.done()`, `.fail()`, `.always()`, `.then()`, status information, response headers, and `abort()`.

~~~js
const request = $.ajax({ url: "/api/summary", dataType: "json" });

request.done(function (summary) {
  renderSummary(summary);
}).fail(function (jqXHR, textStatus, errorThrown) {
  console.error(jqXHR.status, textStatus, errorThrown);
}).always(function () {
  $("#loading").prop("hidden", true);
});

// Cancel this particular request if the user leaves the view.
request.abort();
~~~

Use `.statusCode()` when the interface should react to a specific status:

~~~js
$.ajax({ url: "/api/profile", dataType: "json" })
  .statusCode({
    401: showSignInPrompt,
    404: showMissingProfile
  })
  .fail(showGenericRequestError);
~~~

## Global AJAX events

Global events can manage application-wide loading indicators. They run for requests unless global handling is disabled for that request.

~~~js
$(document)
  .on("ajaxStart.app", function () { $("#global-loading").prop("hidden", false); })
  .on("ajaxStop.app", function () { $("#global-loading").prop("hidden", true); });

// During application teardown:
$(document).off(".app");
~~~

The main event sequence includes `ajaxStart`, `ajaxSend`, `ajaxSuccess` or `ajaxError`, `ajaxComplete`, and `ajaxStop`. Per-request callbacks are often better for local component state because they keep behavior beside the request.

## Avoid risky global defaults

`$.ajaxSetup()` changes defaults for later AJAX calls throughout the page, including calls made by other components. Prefer a small wrapper function with explicit options:

~~~js
function requestJson(url, data) {
  return $.ajax({
    url: url,
    method: "GET",
    data: data,
    dataType: "json",
    timeout: 8000
  });
}
~~~

Advanced extension points include `$.ajaxPrefilter()` for inspecting or adjusting request settings and `$.ajaxTransport()` for custom transport implementations. Most beginners do not need either; use them only for a reusable, well-tested integration.

## Cross-origin and security basics

The browser enforces cross-origin rules. The server must permit the requesting origin and headers. A client setting cannot override server CORS policy. Avoid JSONP for new APIs; it loads executable script and has different security properties from JSON data.

For authenticated state-changing requests, follow the server's CSRF protection design and use HTTPS. Validate authorization and input on the server. Never treat a successful client-side response as proof that user input is safe to render; use `.text()` for plain text.

## Diagnose the request

When a request fails, check the browser Network panel and inspect:

1. Request URL and method.
2. Query string, body, and `Content-Type`.
3. HTTP status and response body.
4. CORS, authentication, and server-side logs.
5. Whether the response matches `dataType`.
6. Whether a timeout or abort occurred.

## Quick questions with solved answers

1. **What does `dataType` describe?** The response format the client expects.
2. **What does `contentType` describe?** The media type of the request body being sent.
3. **How do you stop an in-flight jqXHR request?** Call `.abort()` on the returned jqXHR.
4. **Why avoid `$.ajaxSetup()` in shared applications?** Its global defaults can unexpectedly affect unrelated requests and plugins.
5. **Can client code enable CORS on a server that rejects the origin?** No; the server controls the CORS response.

## Exercises with solved answers

### Exercise 1: Add timeout and JSON response handling

**Solution:**

~~~js
$.ajax({ url: "/api/catalog", dataType: "json", timeout: 5000 })
  .done(renderCatalog)
  .fail(showCatalogError);
~~~

### Exercise 2: Send a JSON update

**Solution:**

~~~js
$.ajax({
  url: "/api/profile",
  method: "PATCH",
  contentType: "application/json; charset=UTF-8",
  dataType: "json",
  data: JSON.stringify({ displayName: "Asha" })
});
~~~

### Exercise 3: Cancel a search request

**Solution:**

~~~js
let activeSearch;

function search(query) {
  if (activeSearch) activeSearch.abort();
  activeSearch = $.getJSON("/api/search", { q: query });
  return activeSearch;
}
~~~

## Coding challenge: Load and render a paged list

Request `/api/tasks` with a page number, show pending state, render task titles safely, display a helpful error, and disable repeated submissions while the request is active.

**Solved solution:**

~~~js
$("#load-tasks").on("click", function () {
  const $button = $(this).prop("disabled", true);
  const page = Number($("#page-number").val()) || 1;
  $("#task-status").text("Loading tasks…");

  $.ajax({
    url: "/api/tasks",
    method: "GET",
    data: { page: page },
    dataType: "json",
    timeout: 8000
  })
    .done(function (tasks) {
      const $list = $("#task-list").empty();
      tasks.forEach(function (task) {
        $list.append($("<li>").text(task.title));
      });
      $("#task-status").text(tasks.length + " tasks loaded.");
    })
    .fail(function (jqXHR, textStatus) {
      const message = textStatus === "timeout"
        ? "The request took too long. Try again."
        : "Tasks could not be loaded.";
      $("#task-status").text(message);
    })
    .always(function () {
      $button.prop("disabled", false);
    });
});
~~~

## Common mistakes

- Confusing the request body `contentType` with the response expectation `dataType`.
- Assuming jQuery can bypass CORS rules or that a POST request alone makes data private.
- Ignoring `.fail()` and leaving users with an endless loading state.
- Rendering response text with `.html()` without validating that markup is trusted.
- Setting global AJAX defaults that silently alter unrelated code.

## Key takeaways

- Make request options explicit and distinguish request encoding from response parsing.
- jqXHR supports success/failure handling and cancellation.
- Use global events for truly global indicators and local callbacks for component state.
- Diagnose failures from the actual request and response; enforce security on the server.

| [Previous: Chapter 052 - Work with Forms and Serialized Data](./052-work-with-forms-and-serialized-data.md) | [Course home](../README.md) | [Next: Chapter 054 - Coordinate Asynchronous Work](./054-coordinate-asynchronous-work.md) |

## References

- [jQuery Ajax](https://api.jquery.com/category/ajax/)
