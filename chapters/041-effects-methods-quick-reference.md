# Chapter 041 - Effects Methods Quick Reference

| [Previous: Chapter 040 - Event Methods Quick Reference](./040-event-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 042 - HTML and DOM Methods Quick Reference](./042-html-and-dom-methods-quick-reference.md) |

**Section:** Reference guides  
**Prerequisites:** jQuery syntax, selectors, and the relevant topic chapters  
**Core idea:** Effects change visibility, opacity, height, or numeric CSS values over time. Choose the simplest method and control queues for repeated actions.

## Example 1

~~~js
$("#notice").fadeIn(180).delay(1200).fadeOut(180);
~~~

## Example 2

~~~js
$("#panel").stop(true, false).slideToggle(200);
~~~

## Methods at a glance

Visibility: show/hide/toggle. Opacity: fadeIn/fadeOut/fadeToggle/fadeTo. Height: slideDown/slideUp/slideToggle. Numeric CSS: animate. Queue control: stop, finish, delay, and queue-related methods.

## Common mistake

Long or queued animation can make interfaces feel unresponsive. Respect reduced motion and keep state understandable even when effects are disabled.

## Quick questions with answers

1. **Which method fades to a chosen opacity?** .fadeTo(duration, opacity).
2. **What is the purpose of .stop(true, false)?** Stop the current effect, clear queued effects, and do not jump to the current effect's end.
3. **How should you use a reference guide?** Confirm the exact inputs and return behavior, then test the method in a small example.

## Exercises with solved answers

### Exercise 1

Fade #toast out after a one-second delay.

**Solution:**

~~~js
$("#toast").delay(1000).fadeOut(200);
~~~

### Exercise 2

What should you verify before adapting a method to a larger component?

**Solution:** Verify the target selection, expected value types, side effects, return value, and behavior when no element matches.

### Exercise 3

Why can a short example still require context?

**Solution:** It may depend on markup, script order, data shape, server behavior, or accessibility state that is not shown in one line.

## Coding challenge: Create an animated accordion button that stops old queued motion and keeps the aria-expanded state aligned.

**Solved solution:**

~~~js
$("#accordion-button").on("click", function () {
  const $button = $(this);
  const open = $button.attr("aria-expanded") === "true";
  $("#accordion-panel").stop(true, false).slideToggle(180);
  $button.attr("aria-expanded", String(!open));
});
~~~

## Key takeaways

- Effects change visibility, opacity, height, or numeric CSS values over time. Choose the simplest method and control queues for repeated actions.
- Check whether methods read, write, filter, traverse, or send a request.
- Test assumptions with a small example before reusing a pattern.

| [Previous: Chapter 040 - Event Methods Quick Reference](./040-event-methods-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 042 - HTML and DOM Methods Quick Reference](./042-html-and-dom-methods-quick-reference.md) |

## References

- [jQuery effects](https://api.jquery.com/category/effects/)
