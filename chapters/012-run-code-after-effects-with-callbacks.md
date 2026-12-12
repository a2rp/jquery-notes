# Chapter 012 - Run Code After Effects with Callbacks

| [Previous: Chapter 011 - Stop Queued Effects](./011-stop-queued-effects.md) | [Course home](../README.md) | [Next: Chapter 013 - Chain jQuery Methods](./013-chain-jquery-methods.md) |

**Section:** Effects  
**Prerequisites:** Basic selectors, event handlers, and a page that loads jQuery  
**Core idea:** An effect callback runs after the selected element's animation completes. Use it for follow-up work that depends on completion, such as updating text or removing an element.

## Example 1

~~~js
$("#hide").on("click", function () {
  $("#message").hide(250, function () {
    $("#status").text("Message is hidden.");
  });
});
~~~

## Example 2

~~~js
$("#toast").fadeOut(300, function () {
  $(this).remove();
});
~~~

## Important details

Callbacks are invoked per matched element, so a callback attached to a collection may run once for each element. Use a counter or a promise-like coordination pattern if you need one action after all elements finish.

- Choose a duration that feels responsive; short effects are usually easier to follow than long waits.
- Keep interaction controls usable without relying on animation.
- Stop or coordinate effects when repeated user actions can start overlapping work.

## Common mistake

Code written immediately after an animated method runs before the animation finishes. Put completion-dependent work in the callback.

## Quick questions with answers

1. **When does an effect callback execute?** After the effect completes for the element that is being animated.
2. **Can a callback run more than once for a multi-element selection?** Yes, it can run once per matched element.
3. **Should a visual effect be the only way a state change is communicated?** No. Pair it with clear text, state, and accessible interaction where appropriate.

## Exercises with solved answers

### Exercise 1

After #panel slides up, write Closed into #status.

**Solution:**

~~~js
$("#panel").slideUp(200, function () {
  $("#status").text("Closed");
});
~~~

### Exercise 2

A user repeats the action quickly several times. What should you consider?

**Solution:** Decide whether effects should queue, stop, or jump to a final state. Use .stop() deliberately when an old queued effect would make the interface feel delayed.

### Exercise 3

How should you keep the interaction understandable to keyboard and assistive-technology users?

**Solution:** Use semantic controls, maintain accurate state such as aria-expanded when relevant, and provide a text or structural state change in addition to motion.

## Coding challenge: Fade a temporary message out, then remove its element only after the fade completes.

**Solved solution:**

~~~js
$("#temporary-message").fadeOut(250, function () {
  $(this).remove();
});
~~~

## Key takeaways

- An effect callback runs after the selected element's animation completes. Use it for follow-up work that depends on completion, such as updating text or removing an element.
- Choose explicit state and timing that fit the user action.
- Test quick repeated actions and keyboard use, not only the ideal click sequence.

| [Previous: Chapter 011 - Stop Queued Effects](./011-stop-queued-effects.md) | [Course home](../README.md) | [Next: Chapter 013 - Chain jQuery Methods](./013-chain-jquery-methods.md) |

## References

- [jQuery effects](https://api.jquery.com/category/effects/)
