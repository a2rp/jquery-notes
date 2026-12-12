# Chapter 013 - Chain jQuery Methods

| [Previous: Chapter 012 - Run Code After Effects with Callbacks](./012-run-code-after-effects-with-callbacks.md) | [Course home](../README.md) | [Next: Chapter 014 - Read Content and Attributes](./014-read-content-and-attributes.md) |

**Section:** Effects  
**Prerequisites:** Basic selectors, event handlers, and a page that loads jQuery  
**Core idea:** Many jQuery methods return the original collection, so several actions can be written in a chain. Keep chains readable and stop chaining when a getter returns a value instead of the collection.

## Example 1

~~~js
$("#notice")
  .text("Saved")
  .addClass("success")
  .fadeIn(180);
~~~

## Example 2

~~~js
const label = $("#notice").text();
$("#notice").addClass("reviewed");
console.log(label);
~~~

## Important details

Formatting each method on its own line makes a long chain easier to inspect. Use .end() to move back to an earlier selection after traversal when that behavior improves clarity.

- Choose a duration that feels responsive; short effects are usually easier to follow than long waits.
- Keep interaction controls usable without relying on animation.
- Stop or coordinate effects when repeated user actions can start overlapping work.

## Common mistake

A getter such as .text() without arguments returns a string, so methods after it are no longer called on a jQuery object.

## Quick questions with answers

1. **Why can methods be chained?** Many setters and effects return the same jQuery collection.
2. **Why does .text().addClass() fail?** The getter .text() returns a string, and strings do not have jQuery's .addClass() method.
3. **Should a visual effect be the only way a state change is communicated?** No. Pair it with clear text, state, and accessible interaction where appropriate.

## Exercises with solved answers

### Exercise 1

Set #status to Ready, add class complete, and show it.

**Solution:**

~~~js
$("#status").text("Ready").addClass("complete").show();
~~~

### Exercise 2

A user repeats the action quickly several times. What should you consider?

**Solution:** Decide whether effects should queue, stop, or jump to a final state. Use .stop() deliberately when an old queued effect would make the interface feel delayed.

### Exercise 3

How should you keep the interaction understandable to keyboard and assistive-technology users?

**Solution:** Use semantic controls, maintain accurate state such as aria-expanded when relevant, and provide a text or structural state change in addition to motion.

## Coding challenge: Write a readable sequence that empties #result, adds class updated, and inserts safe text from #source.

**Solved solution:**

~~~js
const sourceText = $("#source").text();
$("#result")
  .empty()
  .addClass("updated")
  .text(sourceText);
~~~

## Key takeaways

- Many jQuery methods return the original collection, so several actions can be written in a chain. Keep chains readable and stop chaining when a getter returns a value instead of the collection.
- Choose explicit state and timing that fit the user action.
- Test quick repeated actions and keyboard use, not only the ideal click sequence.

| [Previous: Chapter 012 - Run Code After Effects with Callbacks](./012-run-code-after-effects-with-callbacks.md) | [Course home](../README.md) | [Next: Chapter 014 - Read Content and Attributes](./014-read-content-and-attributes.md) |

## References

- [jQuery API documentation](https://api.jquery.com/)
