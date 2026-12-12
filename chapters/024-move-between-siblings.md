# Chapter 024 - Move Between Siblings

| [Previous: Chapter 023 - Find Descendant Elements](./023-find-descendant-elements.md) | [Course home](../README.md) | [Next: Chapter 025 - Filter Traversal Results](./025-filter-traversal-results.md) |

**Section:** DOM traversal  
**Prerequisites:** Selectors and a basic understanding of HTML nesting  
**Core idea:** Sibling methods navigate elements that share a parent. Use .siblings(), .next(), .prev(), .nextAll(), and .prevAll() with selectors to keep the result precise.

## Example 1

~~~js
const $nextRow = $("#row-4").next("tr");
const $previousRow = $("#row-4").prev("tr");
~~~

## Example 2

~~~js
const $otherTabs = $("#active-tab").siblings(".tab");
const $laterSteps = $("#step-2").nextAll(".step");
~~~

## Important details

A sibling selector operates among elements with the same parent. .next() and .prev() inspect only the adjacent element; nextAll/prevAll can return several.

- Traversal starts with the current jQuery collection, not automatically with the whole document.
- Methods return a new collection of related elements and normally do not change the page by themselves.
- Follow traversal with a clear action such as .text(), .addClass(), or .remove().

## Common mistake

Calling .next() does not skip over a different element type unless the selector argument matches; it checks the immediately following sibling element.

## Quick questions with answers

1. **Which method finds the immediately previous sibling?** .prev().
2. **How do you find all later .step siblings?** Use .nextAll('.step').
3. **Does selecting related elements automatically change them?** No. Traversal selects them; a later method performs the update.

## Exercises with solved answers

### Exercise 1

From #selected-tab, select all other elements with class tab sharing its parent.

**Solution:**

~~~js
const $otherTabs = $("#selected-tab").siblings(".tab");
~~~

### Exercise 2

A selector unexpectedly changes a similar widget elsewhere on the page. How can you reduce its scope?

**Solution:** Start from the component root, then use a traversal method such as .find(), .children(), or .closest().

### Exercise 3

You need the fourth element in a jQuery collection. Which zero-based index should .eq() receive?

**Solution:** Use .eq(3), because the first item has index 0.

## Coding challenge: Clicking a tab should deactivate its sibling tabs, activate itself, and update aria-selected values.

**Solved solution:**

~~~js
$("#tabs").on("click", ".tab", function () {
  const $tab = $(this);
  $tab.siblings(".tab")
    .removeClass("active")
    .attr("aria-selected", "false");
  $tab.addClass("active").attr("aria-selected", "true");
});
~~~

## Key takeaways

- Sibling methods navigate elements that share a parent. Use .siblings(), .next(), .prev(), .nextAll(), and .prevAll() with selectors to keep the result precise.
- Choose a traversal method that describes the relationship you need.
- Narrow broad selections and verify the result before applying a destructive action.

| [Previous: Chapter 023 - Find Descendant Elements](./023-find-descendant-elements.md) | [Course home](../README.md) | [Next: Chapter 025 - Filter Traversal Results](./025-filter-traversal-results.md) |

## References

- [jQuery siblings](https://api.jquery.com/category/traversing/tree-traversal/)
