# Chapter 058 - Build and Test a Small jQuery Plugin

| [Previous: Chapter 057 - Set Up Current jQuery Projects](./057-set-up-current-jquery-projects.md) | [Course home](../README.md) | [Course home](../README.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 004, 013, 015, 018, 029, and 056-057  
**Core idea:** A jQuery plugin adds a method to `$.fn`, so callers can apply behavior to a collection and keep chaining. A good plugin has a focused purpose, safe defaults, predictable return behavior, and tests for its public behavior.

## A small chainable plugin

This plugin applies a named visual state to every selected element. The plugin keeps the library reference local, merges caller options into a fresh defaults object, iterates over the selected elements, and returns the collection.

~~~js
(function ($) {
  const previousNoticeState = $.fn.noticeState;
  const defaults = { state: "ready" };

  $.fn.noticeState = function (options) {
    const settings = $.extend({}, defaults, options);

    return this.each(function () {
      const $element = $(this);
      const isReady = settings.state === "ready";

      $element
        .attr("data-state", settings.state)
        .toggleClass("is-ready", isReady)
        .toggleClass("is-error", settings.state === "error");
    });
  };

  $.fn.noticeState.noConflict = function () {
    $.fn.noticeState = previousNoticeState;
    return this;
  };
})(jQuery);
~~~

Use it like any other collection method:

~~~js
$(".notice")
  .noticeState({ state: "ready" })
  .attr("aria-live", "polite");
~~~

Because the plugin returns `this.each(...)`, the caller receives the original jQuery collection and can chain another method.

## Design rules for plugins

- Use a distinct, descriptive method name to reduce collisions.
- Keep defaults local and merge into a new object rather than mutating shared defaults.
- Iterate with `.each()` when behavior applies to each selected element.
- Return the original collection for chainable setter behavior.
- If the method is a getter, document that it returns a value and is not chainable.
- Avoid global variables; accept options or use element attributes for configuration.
- Do not inject option values as HTML unless they are trusted and sanitized.
- Make repeated initialization predictable; do not attach duplicate event handlers accidentally.
- Use `.noConflict()` only when a naming collision must be resolved.

## Test the public behavior

Test what callers can observe: state changes, chaining, multiple elements, empty selections, and cleanup. A browser fixture can be created and removed so it does not affect the page.

~~~js
const $fixture = $(
  "<div class='notice'></div><div class='notice'></div>"
).appendTo("body");

const returned = $fixture.noticeState({ state: "ready" });

console.assert(returned === $fixture, "plugin should return the original collection");
console.assert($fixture.length === 2, "fixture should contain two notices");
console.assert(
  $fixture.filter("[data-state='ready'].is-ready").length === 2,
  "plugin should set ready state on every selected element"
);

$fixture.noticeState({ state: "error" });
console.assert(
  $fixture.filter("[data-state='error'].is-error").length === 2,
  "plugin should update all selected elements to error state"
);

const $empty = $(".does-not-exist").noticeState({ state: "ready" });
console.assert($empty.length === 0, "an empty collection should stay empty");

$fixture.remove();
~~~

For a real project, run plugin tests in an isolated DOM fixture through the project's browser test runner. Avoid tests that depend on timing or unrelated page content.

## Handle plugin cleanup

If a plugin binds events, use a namespace and remove only its handlers during teardown:

~~~js
function attachPluginHandlers($root) {
  $root.on("click.noticePlugin", ".dismiss", dismissNotice);
}

function removePluginHandlers($root) {
  $root.off(".noticePlugin");
}
~~~

For large or stateful plugins, define explicit `init`, `update`, and `destroy` behavior. Store per-element state carefully and remove it when the component is destroyed.

## Quick questions with solved answers

1. **Where are jQuery plugin methods added?** On `$.fn`.
2. **Why return `this.each(...)`?** It processes every selected element and preserves chainability.
3. **Why merge defaults into `{}`?** It avoids mutating the plugin's shared defaults object.
4. **What should a plugin test verify?** Observable behavior such as state, chainability, multiple elements, empty selections, and event cleanup.

## Exercises with solved answers

### Exercise 1: Add a default option

Add `className: "highlighted"` to a plugin's defaults and allow callers to override it.

**Solution:**

~~~js
const defaults = { className: "highlighted" };
const settings = $.extend({}, defaults, options);
$(this).addClass(settings.className);
~~~

### Exercise 2: Preserve chaining

What should a setter-style plugin return after applying changes?

**Solution:** Return the original collection, usually with `return this.each(function () { ... });`.

### Exercise 3: Avoid handler duplication

Use a namespaced delegated handler to attach a dismiss action to dynamic notices and provide cleanup.

**Solution:**

~~~js
function bindDismiss($root) {
  $root.on("click.noticePlugin", ".dismiss", function () {
    $(this).closest(".notice").remove();
  });
}

function unbindDismiss($root) {
  $root.off(".noticePlugin");
}
~~~

## Coding challenge: Build a tested `markComplete` plugin

Create `$.fn.markComplete()` that adds `is-complete`, sets `aria-pressed="true"` on selected controls, returns the original collection, and works on multiple elements. Include a runnable check.

**Solved solution:**

~~~js
(function ($) {
  $.fn.markComplete = function () {
    return this.each(function () {
      $(this)
        .addClass("is-complete")
        .attr("aria-pressed", "true");
    });
  };
})(jQuery);

const $buttons = $("<button></button><button></button>").appendTo("body");
const result = $buttons.markComplete();

console.assert(result === $buttons, "markComplete should remain chainable");
console.assert(
  $buttons.filter(".is-complete[aria-pressed='true']").length === 2,
  "markComplete should update every button"
);

$buttons.remove();
~~~

## Common mistakes

- Adding a plugin method to a local variable instead of `$.fn`.
- Forgetting to return the collection, which breaks chaining.
- Mutating a shared options object or defaults.
- Testing only one element and missing collection behavior.
- Binding events repeatedly without a namespace or teardown path.
- Defining a plugin without checking for name collisions.

## Key takeaways

- Extend `$.fn` with a focused method that respects jQuery collection behavior.
- Use safe defaults, predictable options, and chainable setter returns.
- Test observable behavior with isolated fixtures and include empty/multiple-element cases.
- Namespace plugin events and provide cleanup when the plugin owns handlers.

| [Previous: Chapter 057 - Set Up Current jQuery Projects](./057-set-up-current-jquery-projects.md) | [Course home](../README.md) | [Course home](../README.md) |

## References

- [jQuery plugin authoring](https://learn.jquery.com/plugins/basic-plugin-creation/)
