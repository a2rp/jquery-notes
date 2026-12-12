# Chapter 002 - Understand jQuery and Its Role

| Previous: [Chapter 001 - See the jQuery Learning Roadmap](./001-see-the-jquery-learning-roadmap.md) | [Course home](../README.md) | Next: [Chapter 003 - Set Up a jQuery Page](./003-set-up-a-jquery-page.md) |

**Section:** Foundations, selectors, and events  
**Prerequisites:** Basic HTML and JavaScript  
**Core idea:** jQuery wraps common browser tasks in a consistent collection-based API. A selection can contain zero, one, or many elements, and methods usually operate on all matched elements.

## A library working with the browser

The browser provides the DOM: a tree of elements representing the page. jQuery helps select nodes from that tree and apply common operations. It does not create a separate page model that replaces the DOM; its updates affect the same page your browser renders.

~~~html
<ul id="tasks">
  <li>Read a chapter</li>
  <li>Try an example</li>
  <li>Review the result</li>
</ul>
~~~

~~~js
const $tasks = $("#tasks li");
$tasks.addClass("task-item");
console.log($tasks.length); // 3
~~~

The variable name `$tasks` is a convention that reminds readers it holds a jQuery collection. It is not required syntax.

## One selection, many matched elements

Many jQuery methods apply to every matched element:

~~~js
$(".tip").hide();       // hides every element with class tip
$(".tip").show();       // shows each matched element again
$(".tip").addClass("read");
~~~

When reading a value, jQuery often reads from the first matched element:

~~~js
const firstTip = $(".tip").text();
console.log(firstTip);
~~~

When setting a value, a method commonly applies the value to all matches:

~~~js
$(".tip").text("Remember to save your work.");
~~~

This read-versus-write distinction matters. If you need every individual value, iterate:

~~~js
$(".tip").each(function (index) {
  console.log(index, $(this).text());
});
~~~

## Selection results are not guaranteed

A selector that matches nothing creates an empty collection. Most collection methods simply do nothing on it instead of throwing an error:

~~~js
const $missing = $("#does-not-exist");
console.log($missing.length); // 0
$missing.addClass("active"); // no visible change, no exception
~~~

During development, check selection length when a behavior unexpectedly fails:

~~~js
console.log("buttons found:", $(".save-button").length);
~~~

## jQuery is not magic

The browser still parses HTML, applies CSS, dispatches events, and performs network requests. jQuery provides convenient methods around those capabilities. For example, `on()` registers a browser event handler, while `text()` changes text content in the DOM.

~~~js
$("#notice").on("click", function () {
  $(this).text("This element was clicked.");
});
~~~

Here `this` refers to the DOM element that received the click. Wrapping it with `$()` gives access to jQuery methods.

## Choose the right tool

Use jQuery when it already belongs to the application or when its API improves consistency for the team. For a tiny new feature, a native equivalent may avoid a dependency:

~~~js
document.querySelectorAll(".tip").forEach((tip) => {
  tip.classList.add("read");
});
~~~

Neither style removes the need to understand selectors, events, data flow, security, or accessibility.

## Quick questions with answers

1. **What does `$(".tip")` return?** A jQuery collection containing all elements that match `.tip`.
2. **What happens if a selector matches no elements?** The collection is empty; most collection operations safely affect nothing.
3. **Does `.text("x")` change only the first match?** No. A setter generally applies to every matched element.
4. **What does `.text()` with no argument read?** Text content from the first matched element.

## Exercises with solved answers

### Exercise 1: count matching rows

Given a table whose rows use class `data-row`, write a statement that logs how many rows were found.

**Solution:**

~~~js
console.log($(".data-row").length);
~~~

### Exercise 2: update every status label

Change the text of all `.status` elements to `Ready`.

**Solution:**

~~~js
$(".status").text("Ready");
~~~

### Exercise 3: inspect each result

Log the text of every `.status` element with its zero-based position.

**Solution:**

~~~js
$(".status").each(function (index) {
  console.log(index, $(this).text());
});
~~~

## Coding challenge: mark completed tasks

For every list item inside `#tasks`, add class `task-item`. Also log the task count and each task's text.

**Solved solution:**

~~~js
const $tasks = $("#tasks li");
$tasks.addClass("task-item");
console.log("Task count:", $tasks.length);
$tasks.each(function (index) {
  console.log(`${index + 1}. ${$(this).text()}`);
});
~~~

## Key takeaways

- jQuery selections are collections of matched DOM elements.
- Setters commonly affect every element; getters commonly read from the first.
- An empty selection is a useful clue when debugging a selector.
- `this` inside a handler is a DOM element; use `$(this)` to call jQuery methods on it.

| Previous: [Chapter 001 - See the jQuery Learning Roadmap](./001-see-the-jquery-learning-roadmap.md) | [Course home](../README.md) | Next: [Chapter 003 - Set Up a jQuery Page](./003-set-up-a-jquery-page.md) |

## References

- [jQuery Learning Center: About](https://learn.jquery.com/about-jquery/)
