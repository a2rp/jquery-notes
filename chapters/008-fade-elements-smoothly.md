# Chapter 008 - Fade Elements Smoothly

| [Previous: Chapter 007 - Show and Hide Content](./007-show-and-hide-content.md) | [Course home](../README.md) | [Next: Chapter 009 - Slide Panels Open and Closed](./009-slide-panels-open-and-closed.md) |

**Section:** Effects  
**Prerequisites:** Basic selectors, event handlers, and a page that loads jQuery  
**Core idea:** Fade methods adjust opacity over time. Use .fadeIn(), .fadeOut(), .fadeToggle(), or .fadeTo() to make a visual transition, and keep the final state understandable without animation.

## Example 1

~~~js
$("#success").fadeIn(250);
$("#success").fadeOut(400);
~~~

## Example 2

~~~js
$("#preview").fadeTo(300, 0.45);
$("#preview").fadeTo(300, 1);
~~~

## Important details

.fadeTo(duration, opacity) targets a numeric opacity from 0 to 1. Provide an accessible text/status change too; opacity alone is not a reliable way to explain a state.

- Choose a duration that feels responsive; short effects are usually easier to follow than long waits.
- Keep interaction controls usable without relying on animation.
- Stop or coordinate effects when repeated user actions can start overlapping work.

## Common mistake

A transparent element may still occupy space or remain focusable depending on how it is changed. Use a method that matches the intended visibility and interaction state.

## Quick questions with answers

1. **What opacity does .fadeTo(300, 0.45) request?** 45% opacity over 300 milliseconds.
2. **What does .fadeToggle() do?** It fades the selection in or out based on its current visibility.
3. **Should a visual effect be the only way a state change is communicated?** No. Pair it with clear text, state, and accessible interaction where appropriate.

## Exercises with solved answers

### Exercise 1

Fade #notice out over 200 milliseconds when #dismiss is clicked.

**Solution:**

~~~js
$("#dismiss").on("click", function () {
  $("#notice").fadeOut(200);
});
~~~

### Exercise 2

A user repeats the action quickly several times. What should you consider?

**Solution:** Decide whether effects should queue, stop, or jump to a final state. Use .stop() deliberately when an old queued effect would make the interface feel delayed.

### Exercise 3

How should you keep the interaction understandable to keyboard and assistive-technology users?

**Solution:** Use semantic controls, maintain accurate state such as aria-expanded when relevant, and provide a text or structural state change in addition to motion.

## Coding challenge: Show a confirmation panel with a fade and update an aria-live message when a Save button is clicked.

**Solved solution:**

~~~js
$("#save").on("click", function () {
  $("#confirmation").stop(true, true).fadeIn(180);
  $("#status").text("Your changes have been saved.");
});
~~~

## Key takeaways

- Fade methods adjust opacity over time. Use .fadeIn(), .fadeOut(), .fadeToggle(), or .fadeTo() to make a visual transition, and keep the final state understandable without animation.
- Choose explicit state and timing that fit the user action.
- Test quick repeated actions and keyboard use, not only the ideal click sequence.

| [Previous: Chapter 007 - Show and Hide Content](./007-show-and-hide-content.md) | [Course home](../README.md) | [Next: Chapter 009 - Slide Panels Open and Closed](./009-slide-panels-open-and-closed.md) |

## References

- [jQuery fading effects](https://api.jquery.com/category/effects/fading/)
