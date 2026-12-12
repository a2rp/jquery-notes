# Chapter 040 - Event Methods Quick Reference

| [Previous: Chapter 039 - Selector Methods Quick Reference](./039-selector-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 041 - Effects Methods Quick Reference](./041-effects-methods-quick-reference.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** Event APIs register, remove, or manually trigger handlers. Prefer .on() and .off() for readable and flexible event management.

## Example 1

~~~js
$("#save").on("click", saveDocument);
$("#save").off("click", saveDocument);
~~~

## Example 2

~~~js
$("#list").on("click", ".remove", function (event) {
  event.preventDefault();
  $(this).closest("li").remove();
});
~~~

## Methods at a glance

Use .on(events, [selector], handler) for direct or delegated handlers; .one() for one-time handlers; .off() to remove; .trigger() to dispatch an event when appropriate. Event properties include target, currentTarget, type, and default-prevention methods.

## Common mistake

Attaching the same anonymous handler repeatedly can cause duplicate actions and makes removal difficult. Use a stable function reference or an event namespace.

## Quick questions with answers

1. **What makes an event handler delegated?** The .on() call receives a descendant selector and is attached to a stable ancestor.
2. **How do you stop a link's default navigation inside a handler?** Call event.preventDefault().
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Register a one-time click handler on #intro.

**Solution:**

~~~js
$("#intro").one("click", function () {
  console.log("First click only");
});
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Create a namespaced delegated handler for clicks on .delete buttons within #rows and a matching cleanup call.

**Solved solution:**

~~~js
$("#rows").on("click.rowActions", ".delete", function () {
  $(this).closest("tr").remove();
});
$("#rows").off(".rowActions");
~~~

## Key takeaways

- Event APIs register, remove, or manually trigger handlers. Prefer .on() and .off() for readable and flexible event management.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 039 - Selector Methods Quick Reference](./039-selector-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 041 - Effects Methods Quick Reference](./041-effects-methods-quick-reference.md) |

## References

- [jQuery events](https://api.jquery.com/category/events/)
