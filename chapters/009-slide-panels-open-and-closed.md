# Chapter 009 - Slide Panels Open and Closed

| [Previous: Chapter 008 - Fade Elements Smoothly](./008-fade-elements-smoothly.md) | [Course home](../README.md) | [Next: Chapter 010 - Animate Elements Safely](./010-animate-elements-safely.md) |

**Section:** Effects  
**Prerequisites:** Basic selectors, event handlers, and a page that loads jQuery  
**Core idea:** Slide methods animate an element's height to reveal or conceal it. .slideDown(), .slideUp(), and .slideToggle() are useful for short panels and accordions.

## Example 1

~~~js
$("#faq-answer").hide();
$("#faq-question").on("click", function () {
  $("#faq-answer").slideDown(220);
});
~~~

## Example 2

~~~js
$("#faq-toggle").on("click", function () {
  $("#faq-panel").slideToggle(180);
});
~~~

## Important details

Pair the visual animation with a real button, update aria-expanded, and avoid depending on animation to communicate the only state change.

- Choose a duration that feels responsive; short effects are usually easier to follow than long waits.
- Keep interaction controls usable without relying on animation.
- Stop or coordinate effects when repeated user actions can start overlapping work.

## Common mistake

A hidden panel should not leave its links or controls reachable by keyboard. Use the library's visibility behavior correctly and test keyboard navigation after opening and closing.

## Quick questions with answers

1. **Which method slides an element upward to hide it?** .slideUp().
2. **How can you animate a panel in both directions?** Use .slideToggle() or choose .slideDown()/.slideUp() based on explicit state.
3. **Should a visual effect be the only way a state change is communicated?** No. Pair it with clear text, state, and accessible interaction where appropriate.

## Exercises with solved answers

### Exercise 1

Open #menu with a 150 ms slide when #menu-button is clicked.

**Solution:**

~~~js
$("#menu-button").on("click", function () {
  $("#menu").slideDown(150);
});
~~~

### Exercise 2

A user repeats the action quickly several times. What should you consider?

**Solution:** Decide whether effects should queue, stop, or jump to a final state. Use .stop() deliberately when an old queued effect would make the interface feel delayed.

### Exercise 3

How should you keep the interaction understandable to keyboard and assistive-technology users?

**Solution:** Use semantic controls, maintain accurate state such as aria-expanded when relevant, and provide a text or structural state change in addition to motion.

## Coding challenge: Make a FAQ answer slide open/closed while keeping the toggle button's aria-expanded accurate.

**Solved solution:**

~~~js
$("#faq-button").on("click", function () {
  const $button = $(this);
  const open = $button.attr("aria-expanded") === "true";
  $("#faq-answer").stop(true, true).slideToggle(180);
  $button.attr("aria-expanded", String(!open));
});
~~~

## Key takeaways

- Slide methods animate an element's height to reveal or conceal it. .slideDown(), .slideUp(), and .slideToggle() are useful for short panels and accordions.
- Choose explicit state and timing that fit the user action.
- Test quick repeated actions and keyboard use, not only the ideal click sequence.

| [Previous: Chapter 008 - Fade Elements Smoothly](./008-fade-elements-smoothly.md) | [Course home](../README.md) | [Next: Chapter 010 - Animate Elements Safely](./010-animate-elements-safely.md) |

## References

- [jQuery sliding effects](https://api.jquery.com/category/effects/sliding/)
