# Chapter 056 - Use jQuery Utilities and Collections

| [Previous: Chapter 055 - Measure and Position Elements](./055-measure-and-position-elements.md) | [Course home](../README.md) | [Next: Chapter 057 - Set Up Current jQuery Projects](./057-set-up-current-jquery-projects.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 002, 004, 021, and 045  
**Core idea:** A jQuery object is an ordered collection of DOM elements with methods for selecting and manipulating them. jQuery also provides utility functions for arrays, objects, and DOM relationships.

## Work with a jQuery collection

`.each()` iterates over matched DOM elements. Inside its callback, `this` is the current DOM element; wrap it with `$()` when you need jQuery methods.

~~~js
$(".score").each(function (index) {
  const value = Number($(this).text());
  console.log(index, value);
});
~~~

`.get()` returns a DOM element at an index, or an array of all matched elements when called without an index. `.toArray()` also returns a plain array. `.eq()` returns a jQuery collection containing the indexed element.

~~~js
const $items = $(".item");
const firstDomNode = $items.get(0);
const allDomNodes = $items.toArray();
const $secondItem = $items.eq(1);
~~~

`.end()` returns the previous collection in a chain after a filtering or traversal operation.

~~~js
$(".card")
  .find("button")
  .addClass("compact")
  .end()
  .addClass("has-actions");
~~~

## Iterate and transform JavaScript data

Use `$.each()` to iterate over arrays or object properties. Use `$.map()` to transform values and `$.grep()` to keep values that pass a condition.

~~~js
$.each(["tea", "coffee"], function (index, drink) {
  console.log(index, drink);
});

const prices = $.map([10, 20, 30], function (price) {
  return price * 1.1;
});

const affordable = $.grep(prices, function (price) {
  return price < 25;
});
~~~

For new JavaScript code, native `forEach`, `map`, and `filter` are often more familiar. Do not confuse `$.each()` for data with `.each()` on a jQuery collection.

## Copy and merge objects

`$.extend(target, source)` copies own properties into the target and returns that target. The default is a shallow merge. With a leading `true`, nested plain objects and arrays are merged recursively.

~~~js
const defaults = { theme: "light", pageSize: 20 };
const userOptions = { pageSize: 50 };
const options = $.extend({}, defaults, userOptions);
~~~

For nested configuration:

~~~js
const base = { panel: { color: "blue", open: false } };
const custom = { panel: { open: true } };
const merged = $.extend(true, {}, base, custom);
~~~

Deep merge is not a general-purpose deep clone for every JavaScript type. Avoid merging untrusted keys into sensitive objects, and do not merge into shared defaults if you want them unchanged.

## Convert and inspect values

`$.makeArray()` converts array-like values to a regular array. `$.contains(container, contained)` checks whether one DOM node is a descendant of another; the container is not considered its own descendant. `$.uniqueSort()` removes duplicate nodes and sorts connected nodes in document order.

~~~js
const nodes = $.makeArray(document.querySelectorAll(".notice"));
const insidePanel = $.contains(
  document.getElementById("panel"),
  document.querySelector("#panel .notice")
);

const uniqueInDocumentOrder = $.uniqueSort([
  document.getElementById("second"),
  document.getElementById("first"),
  document.getElementById("second")
]);
~~~

Only use utility methods when they clarify intent. Native `Array.from()`, `Element.contains()`, and `Set` can be clearer in modern code.

## Quick questions with solved answers

1. **What does `.get(0)` return?** The first raw DOM node, not a jQuery collection.
2. **What does `$.grep()` do?** It returns the values that pass a predicate function.
3. **Does `$.extend({}, a, b)` deep-clone nested objects?** No, the normal merge is shallow.
4. **What does `.end()` return?** The previous jQuery collection in a chain.

## Exercises with solved answers

### Exercise 1: Collect names from DOM rows

**Solution:**

~~~js
const names = $(".person-name").map(function () {
  return $(this).text().trim();
}).get();
~~~

### Exercise 2: Keep positive numbers

**Solution:**

~~~js
const positive = $.grep([-2, 0, 4, 9], function (number) {
  return number > 0;
});
~~~

### Exercise 3: Merge options without changing defaults

**Solution:**

~~~js
const defaults = { compact: false, pageSize: 10 };
const settings = $.extend({}, defaults, { pageSize: 25 });
~~~

## Coding challenge: Summarize visible task rows

Build an array of the text labels from visible `.task` elements, then count completed tasks whose row has class `done`.

**Solved solution:**

~~~js
const $visibleTasks = $(".task:visible");
const labels = $visibleTasks.map(function () {
  return $(this).find(".task-label").text().trim();
}).get();

const completedCount = $visibleTasks.filter(".done").length;
$("#task-summary").text(
  labels.length + " visible tasks; " + completedCount + " complete"
);
~~~

## Common mistakes

- Treating a jQuery collection and a raw DOM node as the same type.
- Using `$.each()` on a collection when `.each()` expresses the intent more clearly.
- Expecting a default `$.extend()` call to deep-copy nested data.
- Mutating a shared defaults object when building user-specific options.
- Choosing a library helper when a native array or DOM method is simpler.

## Key takeaways

- A jQuery collection is not a plain array; use `.get()` or `.toArray()` to convert it.
- Distinguish `$.each()` for data from `.each()` for selected DOM nodes.
- `$.extend()` is shallow by default and writes into its target.
- Prefer whichever native or jQuery method makes the operation easiest to understand.

| [Previous: Chapter 055 - Measure and Position Elements](./055-measure-and-position-elements.md) | [Course home](../README.md) | [Next: Chapter 057 - Set Up Current jQuery Projects](./057-set-up-current-jquery-projects.md) |

## References

- [jQuery utilities](https://api.jquery.com/category/miscellaneous/)
