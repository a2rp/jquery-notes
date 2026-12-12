# Chapter 044 - AJAX Methods Quick Reference

| [Previous: Chapter 043 - Traversal Methods Quick Reference](./043-traversal-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 045 - Utility Methods Quick Reference](./045-utility-methods-quick-reference.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** jQuery AJAX methods send asynchronous HTTP requests and expose success/failure handling. Use the endpoint's expected method and format, and always represent pending and error states.

## Example 1

~~~js
$.getJSON("/api/items")
  .done(renderItems)
  .fail(showLoadError);
~~~

## Example 2

~~~js
$.ajax({
  url: "/api/profile",
  method: "POST",
  data: { displayName: $("#name").val() },
  dataType: "json"
}).always(resetSubmitButton);
~~~

## Methods at a glance

Common APIs: .load() for a fragment; $.get() and $.post() for shortcuts; $.getJSON() for JSON retrieval; $.ajax() for detailed options. jqXHR supports .done(), .fail(), and .always().

## Common mistake

A request that works locally can fail because the endpoint, authentication, CORS policy, content type, or server response differs. Inspect the Network panel and response status.

## Quick questions with answers

1. **Which helper specifically requests JSON?** $.getJSON().
2. **Which callback runs after success or failure?** .always().
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Request JSON from /api/profile and show its displayName.

**Solution:**

~~~js
$.getJSON("/api/profile")
  .done(function (profile) {
    $("#display-name").text(profile.displayName);
  });
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Request JSON, render its entries safely, show Loading before the request, and handle failure.

**Solved solution:**

~~~js
$("#status").text("Loading…");
$.getJSON("/api/entries")
  .done(function (entries) {
    const $list = $("#entries").empty();
    entries.forEach(function (entry) {
      $list.append($("<li>").text(entry.title));
    });
    $("#status").text("Loaded " + entries.length + " entries.");
  })
  .fail(function () {
    $("#status").text("Could not load entries.");
  });
~~~

## Key takeaways

- jQuery AJAX methods send asynchronous HTTP requests and expose success/failure handling. Use the endpoint's expected method and format, and always represent pending and error states.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 043 - Traversal Methods Quick Reference](./043-traversal-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 045 - Utility Methods Quick Reference](./045-utility-methods-quick-reference.md) |

## References

- [jQuery Ajax](https://api.jquery.com/category/ajax/)
