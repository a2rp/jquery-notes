# Chapter 025 - Filter Traversal Results

| [Previous: Chapter 024 - Move Between Siblings](./024-move-between-siblings.md) | [Course home](../README.md) | [Next: Chapter 026 - Understand AJAX Requests](./026-understand-ajax-requests.md) |

**Section:** DOM traversal  
**Prerequisites:** Selectors and a basic understanding of HTML nesting  
**Core idea:** Methods such as .filter(), .not(), .first(), .last(), .eq(), and .slice() narrow a collection without repeating the original query.

## Example 1

~~~js
const $visibleRows = $("tbody tr").filter(":visible");
const $unfinished = $(".task").not(".done");
~~~

## Example 2

~~~js
const $first = $(".card").first();
const $third = $(".card").eq(2);
const $later = $(".card").slice(2);
~~~

## Important details

.filter() retains matching elements; .not() excludes them. .eq(index) is zero-based. .first() and .last() express intent more clearly than positional selector strings in many cases.

- Traversal starts with the current jQuery collection, not automatically with the whole document.
- Methods return a new collection of related elements and normally do not change the page by themselves.
- Follow traversal with a clear action such as .text(), .addClass(), or .remove().

## Common mistake

Indexes are zero-based, so .eq(2) selects the third item. Check collection length before relying on a particular index.

## Quick questions with answers

1. **What does .not('.done') do?** It removes elements with class done from the current collection.
2. **Which index selects the third matching element with .eq()?** Index 2.
3. **Does selecting related elements automatically change them?** No. Traversal selects them; a later method performs the update.

## Exercises with solved answers

### Exercise 1

From .task elements, keep only those with class overdue.

**Solution:**

~~~js
const $overdue = $(".task").filter(".overdue");
~~~

### Exercise 2

A selector unexpectedly changes a similar widget elsewhere on the page. How can you reduce its scope?

**Solution:** Start from the component root, then use a traversal method such as .find(), .children(), or .closest().

### Exercise 3

You need the fourth element in a jQuery collection. Which zero-based index should .eq() receive?

**Solution:** Use .eq(3), because the first item has index 0.

## Coding challenge: From #results li, display a count of incomplete items and style the first incomplete one.

**Solved solution:**

~~~js
const $incomplete = $("#results li").not(".complete");
$("#incomplete-count").text($incomplete.length);
$incomplete.first().addClass("next-up");
~~~

## Key takeaways

- Methods such as .filter(), .not(), .first(), .last(), .eq(), and .slice() narrow a collection without repeating the original query.
- Choose a traversal method that describes the relationship you need.
- Narrow broad selections and verify the result before applying a destructive action.

| [Previous: Chapter 024 - Move Between Siblings](./024-move-between-siblings.md) | [Course home](../README.md) | [Next: Chapter 026 - Understand AJAX Requests](./026-understand-ajax-requests.md) |

## References

- [jQuery filter](https://api.jquery.com/filter/)
