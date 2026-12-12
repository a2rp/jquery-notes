# Chapter 045 - Utility Methods Quick Reference

| [Previous: Chapter 044 - AJAX Methods Quick Reference](./044-ajax-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 046 - Attributes and Properties Quick Reference](./046-attributes-and-properties-quick-reference.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** Utility helpers support iteration, mapping, type checks, and object extension. Prefer native JavaScript when it is clearer, but recognize these methods in existing jQuery code.

## Example 1

~~~js
$.each(["red", "green"], function (index, color) {
  console.log(index, color);
});
~~~

## Example 2

~~~js
const options = $.extend({}, defaults, userOptions);
~~~

## Methods at a glance

Useful utilities include $.each() for arrays/objects, collection .each() for matched DOM elements, $.map() for transformation, $.grep() for filtering arrays, and $.extend() for object merging. Check whether an operation mutates its target.

## Common mistake

A shallow object merge does not recursively clone nested objects. Mutating nested values may affect the original object.

## Quick questions with answers

1. **What does $.each() iterate over?** Arrays or object properties.
2. **What can $.extend() do?** Copy properties from source objects into a target object; its default merge is shallow.
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Iterate over the array ['a', 'b'] and log each index and value.

**Solution:**

~~~js
$.each(["a", "b"], function (index, value) {
  console.log(index, value);
});
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Create a new settings object from defaults and user settings without mutating defaults.

**Solved solution:**

~~~js
const defaults = { theme: "light", pageSize: 20 };
const userSettings = { pageSize: 50 };
const settings = $.extend({}, defaults, userSettings);
~~~

## Key takeaways

- Utility helpers support iteration, mapping, type checks, and object extension. Prefer native JavaScript when it is clearer, but recognize these methods in existing jQuery code.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 044 - AJAX Methods Quick Reference](./044-ajax-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 046 - Attributes and Properties Quick Reference](./046-attributes-and-properties-quick-reference.md) |

## References

- [jQuery utilities](https://api.jquery.com/category/miscellaneous/)
