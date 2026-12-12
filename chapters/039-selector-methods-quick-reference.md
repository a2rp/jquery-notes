# Chapter 039 - Selector Methods Quick Reference

| [Previous: Chapter 038 - Navigate the jQuery API Reference](./038-navigate-the-jquery-api-reference.md) | [Course home](../README.md) | [Next: Chapter 040 - Event Methods Quick Reference](./040-event-methods-quick-reference.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** Selectors choose initial elements; filter methods narrow an existing collection. Combine both to write clear, scoped queries.

## Example 1

~~~js
$("#main");
$(".card.featured");
$("nav a[href^='/']");
~~~

## Example 2

~~~js
$(".card").filter(".featured").not(".archived");
$("#items li").eq(2);
~~~

## Methods at a glance

Common selectors: tag, #id, .class, descendant, child, grouped selectors, attribute presence and value, and form-control types. Collection filters include filter, not, has, is, first, last, eq, and slice.

## Common mistake

Avoid deeply positional selectors when a class or data attribute can express intent more clearly. Verify whether the result is one element or many.

## Quick questions with answers

1. **How do you select elements with both .card and .featured?** Use $('.card.featured').
2. **How do you select the fourth item with a collection filter?** Use .eq(3), because indexes begin at zero.
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Select links with target='_blank' inside #resources.

**Solution:**

~~~js
$("#resources a[target='_blank']");
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Select visible .item elements that are not marked .disabled and count them.

**Solved solution:**

~~~js
const $enabledItems = $(".item:visible").not(".disabled");
$("#item-count").text($enabledItems.length);
~~~

## Key takeaways

- Selectors choose initial elements; filter methods narrow an existing collection. Combine both to write clear, scoped queries.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 038 - Navigate the jQuery API Reference](./038-navigate-the-jquery-api-reference.md) | [Course home](../README.md) | [Next: Chapter 040 - Event Methods Quick Reference](./040-event-methods-quick-reference.md) |

## References

- [jQuery selectors](https://api.jquery.com/category/selectors/)
