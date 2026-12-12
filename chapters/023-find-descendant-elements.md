# Chapter 023 - Find Descendant Elements

| [Previous: Chapter 022 - Find Ancestor Elements](./022-find-ancestor-elements.md) | [Course home](../README.md) | [Next: Chapter 024 - Move Between Siblings](./024-move-between-siblings.md) |

**Section:** DOM traversal  
**Prerequisites:** Selectors and a basic understanding of HTML nesting  
**Core idea:** Use .children() to select direct children and .find() to search all descendants. A scoped search keeps component code from affecting similar elements elsewhere.

## Example 1

~~~js
const $directItems = $("#menu").children("li");
const $allLinks = $("#menu").find("a");
~~~

## Example 2

~~~js
const $cardsWithImages = $(".card").has("img.thumbnail");
~~~

## Important details

.children(selector) checks one level down. .find(selector) checks deeper descendants. .has(selector) keeps each selected element that contains at least one matching descendant.

- Traversal starts with the current jQuery collection, not automatically with the whole document.
- Methods return a new collection of related elements and normally do not change the page by themselves.
- Follow traversal with a clear action such as .text(), .addClass(), or .remove().

## Common mistake

Selecting all matching elements from the document can unintentionally update controls in other widgets. Select a component root first, then call .find().

## Quick questions with answers

1. **Does .children('li') include nested list items several levels deep?** No. It selects only direct child li elements.
2. **How can you keep only cards containing an image?** Use $('.card').has('img').
3. **Does selecting related elements automatically change them?** No. Traversal selects them; a later method performs the update.

## Exercises with solved answers

### Exercise 1

Select every button anywhere inside #settings, including nested groups.

**Solution:**

~~~js
const $buttons = $("#settings").find("button");
~~~

### Exercise 2

A selector unexpectedly changes a similar widget elsewhere on the page. How can you reduce its scope?

**Solution:** Start from the component root, then use a traversal method such as .find(), .children(), or .closest().

### Exercise 3

You need the fourth element in a jQuery collection. Which zero-based index should .eq() receive?

**Solution:** Use .eq(3), because the first item has index 0.

## Coding challenge: Mark only .panel elements that contain a checked checkbox with class has-selection.

**Solved solution:**

~~~js
$(".panel").has("input[type='checkbox']:checked").addClass("has-selection");
~~~

## Key takeaways

- Use .children() to select direct children and .find() to search all descendants. A scoped search keeps component code from affecting similar elements elsewhere.
- Choose a traversal method that describes the relationship you need.
- Narrow broad selections and verify the result before applying a destructive action.

| [Previous: Chapter 022 - Find Ancestor Elements](./022-find-ancestor-elements.md) | [Course home](../README.md) | [Next: Chapter 024 - Move Between Siblings](./024-move-between-siblings.md) |

## References

- [jQuery find](https://api.jquery.com/find/)
