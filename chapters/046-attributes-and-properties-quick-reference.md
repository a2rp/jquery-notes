# Chapter 046 - Attributes and Properties Quick Reference

| [Previous: Chapter 045 - Utility Methods Quick Reference](./045-utility-methods-quick-reference.md) | [Course home](../README.md) | [Course home](../README.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** Attributes describe values in HTML markup; properties represent the current live DOM state. jQuery offers .attr(), .removeAttr(), .prop(), and .removeProp() for different jobs.

## Example 1

~~~js
const originalChecked = $("#terms").attr("checked");
const currentChecked = $("#terms").prop("checked");
~~~

## Example 2

~~~js
$("#terms").prop("checked", true);
$("#submit").prop("disabled", false);
$("#link").attr("aria-label", "Open account");
~~~

## Methods at a glance

Use .attr() for values such as href, title, data-* and ARIA attributes. Use .prop() for live booleans and DOM state such as checked, selected, and disabled. Use .removeAttr() to remove an HTML attribute.

## Common mistake

Do not use .removeProp() to remove ordinary HTML attributes or common built-in properties. It is rarely needed in normal UI code.

## Quick questions with answers

1. **Where should you set a checkbox's current checked state?** With .prop('checked', boolean).
2. **Where should you set an accessible label attribute?** With .attr('aria-label', text).
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Set #agree checked and remove the title attribute from #help.

**Solution:**

~~~js
$("#agree").prop("checked", true);
$("#help").removeAttr("title");
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Set a button's disabled property from a boolean canSubmit and update its aria-describedby attribute.

**Solved solution:**

~~~js
$("#submit").prop("disabled", !canSubmit);
$("#submit").attr("aria-describedby", "submit-help");
~~~

## Key takeaways

- Attributes describe values in HTML markup; properties represent the current live DOM state. jQuery offers .attr(), .removeAttr(), .prop(), and .removeProp() for different jobs.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 045 - Utility Methods Quick Reference](./045-utility-methods-quick-reference.md) | [Course home](../README.md) | [Course home](../README.md) |

## References

- [jQuery attributes](https://api.jquery.com/category/attributes/)
