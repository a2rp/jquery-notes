# Chapter 051 - Store and Read Element Data

| [Previous: Chapter 050 - Complete DOM Insertion and Replacement](./050-complete-dom-insertion-and-replacement.md) | [Course home](../README.md) | [Next: Chapter 052 - Work with Forms and Serialized Data](./052-work-with-forms-and-serialized-data.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 014-015, 032, and 042  
**Core idea:** `data-*` attributes store small pieces of declarative HTML metadata. jQuery's `.data()` stores runtime values associated with an element; these are related tools, but they are not the same storage.

## Read data attributes

HTML can describe a component's initial configuration:

~~~html
<button class="product" data-product-id="42" data-in-stock="true">
  View product
</button>
~~~

Read a value through `.data()` using the camel-cased name:

~~~js
const $product = $(".product");
const productId = $product.data("productId");
const inStock = $product.data("inStock");
~~~

When jQuery first reads a `data-*` attribute, it may convert strings that look like booleans, numbers, `null`, or JSON values. If exact text is important, read the attribute directly with `.attr()`.

~~~js
const rawStockText = $product.attr("data-in-stock"); // string, e.g. "true"
const parsedStock = $product.data("inStock");         // may be boolean true
~~~

## Store runtime data

Use `.data(key, value)` for values that belong to a DOM element during the current page session but do not need to be HTML attributes.

~~~js
$("#upload").data("uploadState", {
  status: "ready",
  bytesSent: 0
});

const uploadState = $("#upload").data("uploadState");
~~~

Object form reads or sets several values:

~~~js
$("#map").data({ zoomLevel: 4, selectedPlace: "north" });
const mapData = $("#map").data();
~~~

`$.data(element, key, value)` and `$.removeData(element, key)` provide static forms, though collection methods are easier to read in typical UI code.

~~~js
const element = document.getElementById("status");
$.data(element, "requestCount", 3);
const count = $.data(element, "requestCount");
$.removeData(element, "requestCount");
~~~

## Attribute values and runtime state differ

Changing a value with `.data()` does not update the corresponding HTML attribute. Likewise, after a `data-*` attribute has been read and cached, changing the attribute later may not change the cached value returned by `.data()`.

~~~js
const $panel = $("#panel");
const initialMode = $panel.data("mode");

$panel.attr("data-mode", "compact");
// The HTML attribute changed. A previously cached .data("mode") may remain old.

$panel.data("mode", "compact");
// Runtime jQuery data changed. The data-mode attribute is not updated by this call.
~~~

Choose one source of truth for mutable state. Use attributes for values that should be visible in markup or CSS; use `.data()` for in-memory state owned by behavior code.

## Remove stored data

`.removeData()` removes runtime jQuery data. It does not remove the `data-*` attribute from the HTML element.

~~~js
$("#panel").removeData("mode");
$("#panel").removeAttr("data-mode"); // separate operation, only if intended
~~~

When `.remove()` deletes an element, jQuery cleans up its internal data and event handlers. If you need to preserve the same node and its data while temporarily taking it out of the document, use `.detach()`.

## Quick questions with solved answers

1. **Does `.data("mode", "compact")` update `data-mode` in the HTML?** No; it updates jQuery's runtime data store.
2. **How do you remove runtime data?** Call `.removeData(key)`.
3. **How do you read the literal attribute string?** Use `.attr("data-mode")`.
4. **Which is best for changing component state during a session?** Usually `.data()` or an explicit JavaScript object, provided there is a clear source of truth.

## Exercises with solved answers

### Exercise 1: Read an item identifier

Read `data-item-id` from the clicked button as the value configured on the element.

**Solution:**

~~~js
$(".open-item").on("click", function () {
  const itemId = $(this).data("itemId");
  openItem(itemId);
});
~~~

### Exercise 2: Store a temporary request state

Store `{ loading: true }` on `#results`, then read it back.

**Solution:**

~~~js
$("#results").data("request", { loading: true });
const requestState = $("#results").data("request");
~~~

### Exercise 3: Remove runtime data but keep markup

**Solution:**

~~~js
$("#card").removeData("expanded");
~~~

## Coding challenge: Track a dismissible announcement

The announcement has `data-announcement-id`. When dismissed, record its ID in jQuery runtime data on `#announcement-list`, remove the announcement, and provide a function to check whether an ID was dismissed.

**Solved solution:**

~~~js
function rememberDismissed(id) {
  const $list = $("#announcement-list");
  const dismissed = $list.data("dismissedIds") || [];

  if (!dismissed.includes(id)) dismissed.push(id);
  $list.data("dismissedIds", dismissed);
}

function wasDismissed(id) {
  const dismissed = $("#announcement-list").data("dismissedIds") || [];
  return dismissed.includes(id);
}

$("#announcement-list").on("click", ".dismiss", function () {
  const $announcement = $(this).closest(".announcement");
  rememberDismissed($announcement.data("announcementId"));
  $announcement.remove();
});
~~~

## Common mistakes

- Treating `.data()` and `.attr("data-...")` as interchangeable.
- Storing large application state in DOM elements instead of a clear state object.
- Assuming changing a data attribute automatically changes a cached `.data()` value.
- Forgetting that data read from markup may be converted to another JavaScript type.

## Key takeaways

- Use `data-*` for declarative metadata and `.data()` for runtime element-associated values.
- A `.data()` setter does not mutate the HTML attribute.
- Use `.attr()` when you specifically need the literal attribute string.
- Remove runtime data and markup attributes with their corresponding separate methods.

| [Previous: Chapter 050 - Complete DOM Insertion and Replacement](./050-complete-dom-insertion-and-replacement.md) | [Course home](../README.md) | [Next: Chapter 052 - Work with Forms and Serialized Data](./052-work-with-forms-and-serialized-data.md) |

## References

- [jQuery data](https://api.jquery.com/data/)
