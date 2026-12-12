# Chapter 010 - Animate Elements Safely

| [Previous: Chapter 009 - Slide Panels Open and Closed](./009-slide-panels-open-and-closed.md) | [Course home](../README.md) | [Next: Chapter 011 - Stop Queued Effects](./011-stop-queued-effects.md) |

**Section:** Effects  
**Prerequisites:** Basic selectors, event handlers, and a page that loads jQuery  
**Core idea:** .animate() transitions supported numeric CSS properties from their current values to target values. Use it for small, meaningful motion and keep layout changes controlled.

## Example 1

~~~js
$("#box").animate({
  left: "120px",
  opacity: 0.7
}, 400);
~~~

## Example 2

~~~js
$("#meter").animate({
  width: "+=24px"
}, 250, "swing");
~~~

## Important details

Positioned properties such as left need a positioned element. Prefer CSS transitions for purely presentational motion in new designs; jQuery animation is useful when the target depends on runtime logic.

- Choose a duration that feels responsive; short effects are usually easier to follow than long waits.
- Keep interaction controls usable without relying on animation.
- Stop or coordinate effects when repeated user actions can start overlapping work.

## Common mistake

Animating many layout properties on many elements can cause expensive layout work. Avoid motion that flashes or distracts, and respect reduced-motion preferences in the design.

## Quick questions with answers

1. **What kind of values can .animate() interpolate?** Supported numeric CSS values such as widths, positions, opacity, and related numeric properties.
2. **What does +=24px mean?** Increase the current value by 24 pixels.
3. **Should a visual effect be the only way a state change is communicated?** No. Pair it with clear text, state, and accessible interaction where appropriate.

## Exercises with solved answers

### Exercise 1

Animate #card to opacity 1 and width 240px over 300 ms.

**Solution:**

~~~js
$("#card").animate({ opacity: 1, width: "240px" }, 300);
~~~

### Exercise 2

A user repeats the action quickly several times. What should you consider?

**Solution:** Decide whether effects should queue, stop, or jump to a final state. Use .stop() deliberately when an old queued effect would make the interface feel delayed.

### Exercise 3

How should you keep the interaction understandable to keyboard and assistive-technology users?

**Solution:** Use semantic controls, maintain accurate state such as aria-expanded when relevant, and provide a text or structural state change in addition to motion.

## Coding challenge: Move a positioned box 80 pixels to the right and fade it slightly, then return it to its initial position on a second click.

**Solved solution:**

~~~js
let moved = false;
$("#move-box").on("click", function () {
  moved = !moved;
  $("#box").stop(true, false).animate({
    left: moved ? "+=80px" : "-=80px",
    opacity: moved ? 0.65 : 1
  }, 300);
});
~~~

## Key takeaways

- .animate() transitions supported numeric CSS properties from their current values to target values. Use it for small, meaningful motion and keep layout changes controlled.
- Choose explicit state and timing that fit the user action.
- Test quick repeated actions and keyboard use, not only the ideal click sequence.

| [Previous: Chapter 009 - Slide Panels Open and Closed](./009-slide-panels-open-and-closed.md) | [Course home](../README.md) | [Next: Chapter 011 - Stop Queued Effects](./011-stop-queued-effects.md) |

## References

- [jQuery animate](https://api.jquery.com/animate/)
