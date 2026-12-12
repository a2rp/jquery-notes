# Chapter 007 - Show and Hide Content

| [Previous: Chapter 006 - Respond to Page Events](./006-respond-to-page-events.md) | [Course home](../README.md) | [Next: Chapter 008 - Fade Elements Smoothly](./008-fade-elements-smoothly.md) |

**Section:** Effects  
**Prerequisites:** Basic selectors, event handlers, and a page that loads jQuery  
**Core idea:** Use .show() and .hide() to change whether selected elements are displayed. .toggle() switches between the two states; use it for a button-driven disclosure, not as a substitute for clear state management.

## Example 1

~~~js
$("#details").hide();
$("#show-details").on("click", function () {
  $("#details").show();
});
~~~

## Example 2

~~~js
$("#toggle-details").on("click", function () {
  $("#details").toggle();
});
~~~

## Important details

For a disclosure that communicates its state, update the button label and aria-expanded alongside visibility. Prefer the native details element when its built-in interaction fits.

- Choose a duration that feels responsive; short effects are usually easier to follow than long waits.
- Keep interaction controls usable without relying on animation.
- Stop or coordinate effects when repeated user actions can start overlapping work.

## Common mistake

Calling .toggle() repeatedly from unrelated handlers can make the interface state confusing. If the desired state is known, call .show() or .hide() explicitly.

## Quick questions with answers

1. **Which method makes an element visible?** .show().
2. **Which method switches between visible and hidden?** .toggle().
3. **Should a visual effect be the only way a state change is communicated?** No. Pair it with clear text, state, and accessible interaction where appropriate.

## Exercises with solved answers

### Exercise 1

Write a click handler that hides #hint when #hide-hint is pressed.

**Solution:**

~~~js
$("#hide-hint").on("click", function () {
  $("#hint").hide();
});
~~~

### Exercise 2

A user repeats the action quickly several times. What should you consider?

**Solution:** Decide whether effects should queue, stop, or jump to a final state. Use .stop() deliberately when an old queued effect would make the interface feel delayed.

### Exercise 3

How should you keep the interaction understandable to keyboard and assistive-technology users?

**Solution:** Use semantic controls, maintain accurate state such as aria-expanded when relevant, and provide a text or structural state change in addition to motion.

## Coding challenge: Create a button that toggles #answer and updates its own text and expanded state.

**Solved solution:**

~~~js
$("#answer-toggle").on("click", function () {
  const $button = $(this);
  const isOpen = $button.attr("aria-expanded") === "true";
  $("#answer").toggle(!isOpen);
  $button.attr("aria-expanded", String(!isOpen));
  $button.text(isOpen ? "Show answer" : "Hide answer");
});
~~~

## Key takeaways

- Use .show() and .hide() to change whether selected elements are displayed. .toggle() switches between the two states; use it for a button-driven disclosure, not as a substitute for clear state management.
- Choose explicit state and timing that fit the user action.
- Test quick repeated actions and keyboard use, not only the ideal click sequence.

| [Previous: Chapter 006 - Respond to Page Events](./006-respond-to-page-events.md) | [Course home](../README.md) | [Next: Chapter 008 - Fade Elements Smoothly](./008-fade-elements-smoothly.md) |

## References

- [jQuery show and hide](https://api.jquery.com/category/effects/basics/)
