# Chapter 043 - Traversal Methods Quick Reference

| [Previous: Chapter 042 - HTML and DOM Methods Quick Reference](./042-html-and-dom-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 044 - AJAX Methods Quick Reference](./044-ajax-methods-quick-reference.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** Traversal methods follow parent/child/sibling relationships from a starting selection and can narrow the result along the way.

## Example 1

~~~js
$(this).closest(".card");
$("#menu").children("li");
$("#form").find("input");
~~~

## Example 2

~~~js
$("#active").siblings(".tab");
$("#current").nextAll(".step");
~~~

## Methods at a glance

Ancestors: parent, parents, parentsUntil, closest. Descendants: children, find, has. Siblings: siblings, next, prev, nextAll, prevAll, nextUntil, prevUntil. Filtering: filter, not, is, first, last, eq, slice, end.

## Common mistake

Traversal follows the DOM tree, not visual layout. CSS grid/flex order can make visual neighbors differ from DOM siblings.

## Quick questions with answers

1. **Which method finds the closest wrapper including the starting element if it matches?** .closest(selector).
2. **Which method selects direct children only?** .children().
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Find the closest .card ancestor of the clicked .edit control.

**Solution:**

~~~js
$(this).closest(".card");
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Clicking an .edit button should find its card and set the card's .status text to Editing.

**Solved solution:**

~~~js
$("#cards").on("click", ".edit", function () {
  $(this).closest(".card").find(".status").text("Editing");
});
~~~

## Key takeaways

- Traversal methods follow parent/child/sibling relationships from a starting selection and can narrow the result along the way.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 042 - HTML and DOM Methods Quick Reference](./042-html-and-dom-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 044 - AJAX Methods Quick Reference](./044-ajax-methods-quick-reference.md) |

## References

- [jQuery traversing](https://api.jquery.com/category/traversing/)
