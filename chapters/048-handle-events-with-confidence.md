# Chapter 048 - Handle Events with Confidence

| [Previous: Chapter 047 - Build Precise jQuery Selectors](./047-build-precise-jquery-selectors.md) | [Course home](../README.md) | [Next: Chapter 049 - Control Effects and Animation Queues](./049-control-effects-and-animation-queues.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 006, 024, and 040  
**Core idea:** Events connect user actions to behavior. Use `.on()` to register handlers, `.off()` to remove them, and delegated handlers when matching elements may be added later.

## Direct and delegated handlers

A direct handler is attached to the selected element. A delegated handler is attached to a stable ancestor and filters bubbled events by a selector.

~~~js
$("#save").on("click", function () {
  $("#status").text("Saved");
});

$("#task-list").on("click", ".remove-task", function () {
  $(this).closest("li").remove();
});
~~~

Delegation is useful for rows or cards inserted after page load. Keep the ancestor reasonably close to the matching controls.

## Common event types

~~~js
$("#search").on("input", updatePreview);
$("#category").on("change", updateResults);
$("#account-form").on("submit", submitAccountForm);
$("#email").on("focus blur", updateFocusStyle);
$(document).on("keydown", handleShortcut);
~~~

Use `input` for immediate text changes and `change` for committed control changes. For keyboard input, prefer semantic keys:

~~~js
$(document).on("keydown", function (event) {
  if (event.key === "Escape") closeDialog();
  if (event.key === "Enter" && event.ctrlKey) saveDraft();
});
~~~

## Understand the event object

`target` is where the event began. `currentTarget` is the element whose handler is currently running. In a delegated handler, `delegateTarget` is the element where `.on()` was attached; `this` is the matching descendant.

~~~js
$("#results").on("click", ".result-link", function (event) {
  console.log(event.target);         // exact clicked node
  console.log(event.currentTarget);  // handler's matching element
  console.log(event.delegateTarget); // #results
  console.log(this);                 // matching .result-link
});
~~~

Cancel default browser behavior with `preventDefault()`. Stop bubbling only when a parent handler must not receive the event. `stopImmediatePropagation()` also prevents later handlers on that same element from running, so use it sparingly.

~~~js
$("a[data-confirm]").on("click", function (event) {
  if (!window.confirm("Continue?")) event.preventDefault();
});
~~~

## Namespaces and cleanup

Namespaces make it possible to remove only the handlers owned by one feature.

~~~js
function openPanel() {
  $(document).on("keydown.settingsPanel", handlePanelKeys);
}

function closePanel() {
  $(document).off("keydown.settingsPanel", handlePanelKeys);
}
~~~

For a component, remove its namespaced handlers during teardown:

~~~js
$("#cart").on("click.cart", ".remove", removeCartItem);
$("#cart").off(".cart");
~~~

Use `.one()` for a handler that should run only once:

~~~js
$("#welcome").one("click", function () {
  $(this).text("Thanks for clicking");
});
~~~

## Triggering events

`.trigger()` runs jQuery handlers and can invoke browser behavior associated with the event. Use it when an event is a meaningful part of the interaction, not as a substitute for calling a function directly.

~~~js
$("#search").trigger("input");
~~~

`.triggerHandler()` runs jQuery handlers on the first matched element without bubbling and without invoking the browser's native default action. Its return value is the last handler's returned value.

~~~js
$("#status").on("status:read", function () {
  return $(this).text();
});
const statusText = $("#status").triggerHandler("status:read");
~~~

For custom events, pass data to a handler explicitly:

~~~js
$("#cart").on("cart:itemAdded", function (event, itemName) {
  $("#cart-message").text(itemName + " added");
});
$("#cart").trigger("cart:itemAdded", ["Notebook"]);
~~~

## Exercises with solved answers

### Exercise 1: Handle new delete buttons

Add a delegated click handler on `#rows` that removes the clicked button's row.

**Solution:**

~~~js
$("#rows").on("click", ".delete-row", function () {
  $(this).closest("tr").remove();
});
~~~

### Exercise 2: Close a dialog with Escape

Register a document key handler and remove it when the dialog closes.

**Solution:**

~~~js
function handleDialogKey(event) {
  if (event.key === "Escape") closeDialog();
}

function showDialog() {
  $(document).on("keydown.dialog", handleDialogKey);
}

function closeDialog() {
  $(document).off("keydown.dialog", handleDialogKey);
}
~~~

### Exercise 3: Avoid a form's page reload

**Solution:**

~~~js
$("#profile-form").on("submit", function (event) {
  event.preventDefault();
  saveProfile();
});
~~~

## Coding challenge: Accessible expandable details

Create a delegated click handler for dynamically added `.details-toggle` buttons. It should update `aria-expanded` and reveal the associated panel. A second click should close it.

**Solved solution:**

~~~js
$("#details-list").on("click", ".details-toggle", function () {
  const $button = $(this);
  const isOpen = $button.attr("aria-expanded") === "true";
  const $panel = $("#" + $.escapeSelector($button.attr("aria-controls")));

  $button.attr("aria-expanded", String(!isOpen));
  $panel.prop("hidden", isOpen);
});
~~~

## Common mistakes

- Binding directly to elements that do not exist yet instead of delegating from a stable ancestor.
- Removing every handler with `.off("click")` when only one feature's handler should be removed.
- Confusing `event.target` with the delegated matching element.
- Using `.trigger("click")` to bypass normal validation or application rules.
- Relying on deprecated shorthand event-binding methods in new code; prefer `.on()` and `.off()`.

## Key takeaways

- Use direct handlers for stable elements and delegated handlers for dynamic descendants.
- Namespaces make event cleanup precise.
- Use `event.key`, `preventDefault()`, and propagation controls with a clear reason.
- Prefer updating component state and calling functions directly when no real event needs to be simulated.

| [Previous: Chapter 047 - Build Precise jQuery Selectors](./047-build-precise-jquery-selectors.md) | [Course home](../README.md) | [Next: Chapter 049 - Control Effects and Animation Queues](./049-control-effects-and-animation-queues.md) |

## References

- [jQuery events](https://api.jquery.com/category/events/)
