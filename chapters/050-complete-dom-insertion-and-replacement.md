# Chapter 050 - Complete DOM Insertion and Replacement

| [Previous: Chapter 049 - Control Effects and Animation Queues](./049-control-effects-and-animation-queues.md) | [Course home](../README.md) | [Next: Chapter 051 - Store and Read Element Data](./051-store-and-read-element-data.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 014-017 and 042  
**Core idea:** DOM manipulation methods insert, copy, wrap, replace, or remove elements. Choose the method by describing where the new content belongs and whether the original node should survive.

## Insert inside and around an element

The paired methods below produce similar placement but read in opposite directions:

~~~js
// Inside #messages, at the end:
$("#messages").append($("<p>").text("Saved"));

// Same placement, read from the new content:
$("<p>").text("Saved").appendTo("#messages");

// At the beginning of the container:
$("#messages").prepend($("<p>").text("Newest"));

// Just before or after the matched element:
$("#current").before($('<span class="marker">Start</span>'));
$("#current").after($('<span class="marker">End</span>'));
~~~

Use `.insertBefore()` and `.insertAfter()` when you want to begin with the content being moved:

~~~js
$("<li>").text("New task").insertBefore("#first-task");
~~~

When inserting one element into several target elements, jQuery may clone it for additional targets. Keep a reference to the original only when you understand which inserted node it represents.

## Copy, detach, and remove

`.clone()` creates a copy. Events and jQuery data are not copied by default. Passing `true` copies them for the root element and descendants.

~~~js
const $copy = $("#template-card").clone();
const $copyWithHandlers = $("#interactive-card").clone(true, true);
~~~

Cloning event handlers can duplicate behavior unexpectedly. For most templates, clone markup and then attach a delegated handler to a stable parent.

`.remove()` removes the element and its jQuery data/handlers. `.detach()` removes it while preserving its data and handlers, which can be useful if the same node will be reinserted.

~~~js
const $savedPanel = $("#settings-panel").detach();
$("#drawer").append($savedPanel); // same nodes and handlers return

$(".temporary-hint").remove(); // discard these nodes
~~~

`.empty()` removes descendants but keeps the selected container.

## Replace elements

`.replaceWith()` replaces the selected nodes and returns the removed nodes. `.replaceAll()` starts with the replacement content and replaces the targets.

~~~js
const $oldMessage = $("#message").replaceWith(
  $("<p>", { id: "message", text: "Updated" })
);

$("<span class='archived-label'>Archived</span>").replaceAll(".old-label");
~~~

Build content with DOM methods and `.text()` when values can contain user-provided text. Avoid concatenating untrusted strings into an HTML string.

## Wrap and unwrap content

`.wrap()` wraps each matched element individually. `.wrapAll()` places one wrapper around the whole set. `.wrapInner()` wraps the contents inside each matched element. `.unwrap()` removes the parent while keeping the matched elements.

~~~js
$(".tip").wrap("<aside class='tip-frame'></aside>");

$(".chapter").wrapAll("<div class='chapter-group'></div>");

$(".description").wrapInner("<span class='description-text'></span>");

$(".description-text").unwrap(); // keep the text span; remove its parent
~~~

Use these methods only when the resulting HTML structure is valid. For semantic structure, creating the right element in the original markup is often clearer.

## Quick questions with solved answers

1. **Which method keeps a container but removes its children?** `.empty()`.
2. **Which method removes a node while preserving its jQuery data for later reinsertion?** `.detach()`.
3. **Does `.clone()` copy events by default?** No. Event/data copying must be explicitly requested.
4. **What is the difference between `.wrap()` and `.wrapAll()`?** `.wrap()` gives each matched node its own wrapper; `.wrapAll()` uses one wrapper around the entire matched set.

## Exercises with solved answers

### Exercise 1: Add a safe list item

Take text from `#task-name` and append it as a new item in `#tasks`.

**Solution:**

~~~js
const taskText = $("#task-name").val().trim();
if (taskText) $("#tasks").append($("<li>").text(taskText));
~~~

### Exercise 2: Move a panel temporarily

Remove `#help-panel` from the page, keep its handlers, and append it to `#drawer`.

**Solution:**

~~~js
const $helpPanel = $("#help-panel").detach();
$("#drawer").append($helpPanel);
~~~

### Exercise 3: Wrap each warning separately

**Solution:**

~~~js
$(".warning").wrap("<section class='warning-frame'></section>");
~~~

## Coding challenge: Add removable cards safely

When `#add-card` is clicked, read `#card-title` and append a card containing the title and a Remove button. Use delegated events so every new card can be removed.

**Solved solution:**

~~~js
$("#add-card").on("click", function () {
  const title = $("#card-title").val().trim();
  if (!title) return;

  const $card = $("<article>", { class: "card" });
  $card.append($("<h2>").text(title));
  $card.append($("<button>", {
    type: "button",
    class: "remove-card",
    text: "Remove"
  }));
  $("#card-list").append($card);
  $("#card-title").val("");
});

$("#card-list").on("click", ".remove-card", function () {
  $(this).closest(".card").remove();
});
~~~

## Common mistakes

- Confusing insertion inside an element (`append`) with insertion beside it (`after`).
- Cloning interactive nodes with copied handlers and accidentally running behavior twice.
- Using `.remove()` when a node's event handlers need to survive temporary removal.
- Assuming `.replaceWith()` returns the new node; it returns the removed selection.
- Constructing markup by concatenating untrusted text.

## Key takeaways

- Pick insertion methods by location: inside, before, or after.
- Use `.detach()` for temporary removal and `.remove()` for permanent cleanup.
- Clones do not copy events by default; be intentional when copying data and handlers.
- Use `.text()` for dynamic plain text and keep generated structures semantic.

| [Previous: Chapter 049 - Control Effects and Animation Queues](./049-control-effects-and-animation-queues.md) | [Course home](../README.md) | [Next: Chapter 051 - Store and Read Element Data](./051-store-and-read-element-data.md) |

## References

- [jQuery DOM insertion](https://api.jquery.com/category/manipulation/dom-insertion-inside/)
