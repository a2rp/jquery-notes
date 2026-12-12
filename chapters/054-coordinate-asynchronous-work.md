# Chapter 054 - Coordinate Asynchronous Work

| [Previous: Chapter 053 - Configure and Diagnose AJAX Requests](./053-configure-and-diagnose-ajax-requests.md) | [Course home](../README.md) | [Next: Chapter 055 - Measure and Position Elements](./055-measure-and-position-elements.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 026, 028, and 053  
**Core idea:** An asynchronous operation finishes later. Promise-style APIs let code react to success or failure without blocking the page or nesting callbacks deeply.

## jqXHR promise methods

An AJAX request returns a jqXHR object with `.done()`, `.fail()`, `.always()`, and `.then()` methods.

~~~js
$.getJSON("/api/profile")
  .done(function (profile) {
    $("#profile-name").text(profile.name);
  })
  .fail(function () {
    $("#profile-status").text("Profile unavailable");
  })
  .always(function () {
    $("#profile-loading").prop("hidden", true);
  });
~~~

Use `.then()` when transforming a value or returning another promise-like operation:

~~~js
function loadProfileName() {
  return $.getJSON("/api/profile").then(function (profile) {
    return profile.name;
  });
}

loadProfileName().done(function (name) {
  $("#profile-name").text(name);
});
~~~

## Wait for multiple operations with `$.when()`

`$.when()` resolves when all supplied promise-like values resolve. Its callback receives each operation's result; for jqXHR, each result commonly arrives as an array containing data, status text, and jqXHR.

~~~js
const profileRequest = $.getJSON("/api/profile");
const settingsRequest = $.getJSON("/api/settings");

$.when(profileRequest, settingsRequest)
  .done(function (profileResult, settingsResult) {
    const profile = profileResult[0];
    const settings = settingsResult[0];
    renderDashboard(profile, settings);
  })
  .fail(showDashboardError);
~~~

If one request fails, the combined operation fails. Handle partial-success behavior explicitly if the page can still be useful with only one result.

## Create a Deferred only when you own a callback API

`$.Deferred()` can adapt a callback-based operation into a promise-like object. Keep the Deferred private and return its promise so callers cannot resolve it themselves.

~~~js
function loadLegacyWidget() {
  const deferred = $.Deferred();

  legacyWidgetApi(function (error, value) {
    if (error) deferred.reject(error);
    else deferred.resolve(value);
  });

  return deferred.promise();
}

loadLegacyWidget()
  .done(renderWidget)
  .fail(showWidgetError);
~~~

Do not create a Deferred just to wrap an API that already returns a promise. Return that promise directly; fewer wrappers mean fewer places to forget success or failure.

## Native Promise interoperability

In modern JavaScript, `async` functions and native Promises are often the simplest choice for new application logic. A jqXHR has a `.then()` method and can be awaited in modern environments, but be clear about which error values the project expects.

~~~js
async function showProfile() {
  try {
    const profile = await $.getJSON("/api/profile");
    $("#profile-name").text(profile.name);
  } catch (error) {
    $("#profile-status").text("Could not load profile");
  }
}
~~~

When adapting callback code, preserve the original error instead of converting failures into success values accidentally.

## Know your build

The full library build and the slim build do not contain identical modules. The slim distribution omits Deferred and callback/queue modules in current releases. If a project imports the slim build, verify which APIs are present; use native Promises when they meet the need or select a build that includes the required module.

## Quick questions with solved answers

1. **Which jqXHR method runs after either success or failure?** `.always()`.
2. **What does `$.when(a, b)` help with?** Waiting for multiple promise-like operations to settle successfully before running the combined success handler.
3. **Why return `deferred.promise()` instead of the Deferred itself?** It exposes observation methods without letting consumers resolve or reject the operation.
4. **Should every promise be wrapped in a new Deferred?** No; return an existing promise directly.

## Exercises with solved answers

### Exercise 1: Wait for a list and its summary

**Solution:**

~~~js
$.when(
  $.getJSON("/api/items"),
  $.getJSON("/api/summary")
).done(function (itemsResult, summaryResult) {
  renderItems(itemsResult[0]);
  renderSummary(summaryResult[0]);
}).fail(showLoadError);
~~~

### Exercise 2: Return a transformed request result

Return the number of items from a JSON response containing an `items` array.

**Solution:**

~~~js
function loadItemCount() {
  return $.getJSON("/api/items").then(function (response) {
    return response.items.length;
  });
}
~~~

### Exercise 3: Hide a spinner after either outcome

**Solution:**

~~~js
$.getJSON("/api/stats")
  .done(renderStats)
  .fail(showStatsError)
  .always(function () { $("#stats-spinner").prop("hidden", true); });
~~~

## Coding challenge: Load a dashboard concurrently

Load account and notifications concurrently, render both only after both requests succeed, show a useful failure message, and hide the spinner in every case.

**Solved solution:**

~~~js
$("#dashboard-spinner").prop("hidden", false);

$.when(
  $.getJSON("/api/account"),
  $.getJSON("/api/notifications")
)
  .done(function (accountResult, notificationsResult) {
    renderAccount(accountResult[0]);
    renderNotifications(notificationsResult[0]);
  })
  .fail(function () {
    $("#dashboard-status").text("The dashboard could not be loaded.");
  })
  .always(function () {
    $("#dashboard-spinner").prop("hidden", true);
  });
~~~

## Common mistakes

- Nesting callbacks when independent requests could run concurrently.
- Using `$.when()` but forgetting that jqXHR results include additional metadata.
- Creating a Deferred wrapper around an API that already returns a promise.
- Returning the mutable Deferred instead of its read-only promise interface.
- Assuming the slim build contains every module from the full build.

## Key takeaways

- Use jqXHR promise methods for request success, failure, and cleanup.
- Use `$.when()` to coordinate independent operations.
- Use Deferred to adapt a callback API you own, not as routine promise boilerplate.
- Prefer native Promise patterns for new code when they simplify the application, and verify library build contents.

| [Previous: Chapter 053 - Configure and Diagnose AJAX Requests](./053-configure-and-diagnose-ajax-requests.md) | [Course home](../README.md) | [Next: Chapter 055 - Measure and Position Elements](./055-measure-and-position-elements.md) |

## References

- [jQuery Deferred objects](https://api.jquery.com/category/deferred-object/)
