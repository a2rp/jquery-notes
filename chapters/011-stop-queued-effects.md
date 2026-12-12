# Chapter 011 - Stop Queued Effects

| [Previous: Chapter 010 - Animate Elements Safely](./010-animate-elements-safely.md) | [Course home](../README.md) | [Next: Chapter 012 - Run Code After Effects with Callbacks](./012-run-code-after-effects-with-callbacks.md) |

**Section:** Effects  
**Prerequisites:** Basic selectors, event handlers, and a page that loads jQuery  
**Core idea:** .stop() stops the current animation; its flags control whether queued work is cleared and whether the current animation jumps to its end.

## Example 1

~~~js
$("#panel").stop();
~~~

## Example 2

~~~js
$("#panel").stop(true, true).slideToggle(180);
~~~

## Important details

.stop(true, true) clears queued animations and jumps the current one to its end before the new effect. .stop(true, false) clears the queue but leaves the current effect at its current position.

- Choose a duration that feels responsive; short effects are usually easier to follow than long waits.
- Keep interaction controls usable without relying on animation.
- Stop or coordinate effects when repeated user actions can start overlapping work.

## Common mistake

Using clearQueue or jumpToEnd without understanding the desired state can make a panel look stuck or cause callbacks to fire unexpectedly. Test rapid repeated clicks.

## Quick questions with answers

1. **What does the first boolean in .stop(true, false) do?** It clears the queued animations.
2. **What does the second boolean do when true?** It jumps the current animation to its end state.
3. **Should a visual effect be the only way a state change is communicated?** No. Pair it with clear text, state, and accessible interaction where appropriate.

## Exercises with solved answers

### Exercise 1

Stop the current and queued animations on #notice without jumping to the end.

**Solution:**

~~~js
$("#notice").stop(true, false);
~~~

### Exercise 2

A user repeats the action quickly several times. What should you consider?

**Solution:** Decide whether effects should queue, stop, or jump to a final state. Use .stop() deliberately when an old queued effect would make the interface feel delayed.

### Exercise 3

How should you keep the interaction understandable to keyboard and assistive-technology users?

**Solution:** Use semantic controls, maintain accurate state such as aria-expanded when relevant, and provide a text or structural state change in addition to motion.

## Coding challenge: Make a frequently clicked panel toggle smoothly without building a long queue.

**Solved solution:**

~~~js
$("#panel-toggle").on("click", function () {
  $("#panel").stop(true, false).slideToggle(180);
});
~~~

## Key takeaways

- .stop() stops the current animation; its flags control whether queued work is cleared and whether the current animation jumps to its end.
- Choose explicit state and timing that fit the user action.
- Test quick repeated actions and keyboard use, not only the ideal click sequence.

| [Previous: Chapter 010 - Animate Elements Safely](./010-animate-elements-safely.md) | [Course home](../README.md) | [Next: Chapter 012 - Run Code After Effects with Callbacks](./012-run-code-after-effects-with-callbacks.md) |

## References

- [jQuery stop](https://api.jquery.com/stop/)
