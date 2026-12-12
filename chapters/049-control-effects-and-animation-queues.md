# Chapter 049 - Control Effects and Animation Queues

| [Previous: Chapter 048 - Handle Events with Confidence](./048-handle-events-with-confidence.md) | [Course home](../README.md) | [Next: Chapter 050 - Complete DOM Insertion and Replacement](./050-complete-dom-insertion-and-replacement.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 007-012 and 041  
**Core idea:** jQuery effects normally enter an element's `fx` queue. Queue controls help you decide what should happen when several effects are requested before earlier ones finish.

## How the default queue works

Effects such as `.fadeIn()` and `.animate()` are queued in order. A second animation normally waits until the first finishes.

~~~js
$("#toast")
  .fadeIn(200)
  .delay(1200)
  .fadeOut(200);
~~~

`.delay(milliseconds)` postpones the next queued action. It does not delay unrelated JavaScript and is not a replacement for a timer when no effects queue is involved.

## Stop, clear, or finish

`.stop(clearQueue, jumpToEnd)` lets you decide whether to discard waiting work and whether the current effect should jump to its end state.

~~~js
// Stop current motion and keep queued effects.
$("#panel").stop();

// Stop current motion and discard queued effects.
$("#panel").stop(true, false);

// Stop current motion, clear the queue, and jump to the current end state.
$("#panel").stop(true, true);
~~~

`.finish()` completes the current animation and all queued animations immediately, applying their final values. This is useful when a control needs to settle into a known final state.

~~~js
$("#panel").finish();
~~~

The correct choice depends on the interface. For a toggle button clicked rapidly, clearing stale motion before starting a fresh animation often prevents an unexpectedly long backlog.

## Queues in practice

`.queue()` reads the queue when called without arguments. To add custom work, provide a function and call `next()` when that function is done.

~~~js
const pendingEffects = $("#box").queue("fx");
console.log(pendingEffects.length);

$("#box").queue(function (next) {
  $(this).addClass("ready");
  next(); // allow the next queued function to start
});
~~~

Use `.dequeue()` to start a manually managed named queue. Avoid manipulating a queue unless you need that extra control; normal effect chaining is easier for most interfaces.

~~~js
$("#box").queue("steps", function (next) {
  $(this).text("Step one");
  next();
}).queue("steps", function (next) {
  $(this).text("Step two");
  next();
});
$("#box").dequeue("steps");
~~~

`.clearQueue()` removes waiting work but does not stop the animation already running:

~~~js
$("#box").clearQueue("fx");
~~~

## Observe when effects finish

For one effect, a callback is usually clearest. For a collection of elements with queued effects, `.promise("fx")` resolves after all their `fx` queues are empty.

~~~js
$(".tile").fadeOut(180).promise("fx").done(function () {
  $("#status").text("All tiles are hidden");
});
~~~

If the project uses the slim build, verify that the required effect and deferred modules are included. For simple UI timing, native Promises or a single callback may be a better fit.

## Respect reduced motion

Motion should not carry essential information by itself. Offer immediate state changes when a visitor requests reduced motion.

~~~js
const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
const duration = reduceMotion ? 0 : 180;

$("#menu").stop(true, false).slideToggle(duration);
~~~

Keep `aria-expanded`, `hidden`, and other state in sync with the final UI state instead of inferring state from an animation still in progress.

## Quick questions with solved answers

1. **Does `.clearQueue()` stop the currently running animation?** No; it removes waiting queue items. Use `.stop()` to stop current motion.
2. **What does `.finish()` do?** It completes the current and queued effects at their end values.
3. **Why call `next()` in a custom queue function?** It signals that the current function is done and the queue may continue.
4. **When does `.promise("fx")` resolve?** When the selected elements' `fx` queues have completed.

## Exercises with solved answers

### Exercise 1: Restart an accordion transition cleanly

Stop its current transition, clear waiting effects, and start a 180ms slide toggle.

**Solution:**

~~~js
$("#accordion-panel").stop(true, false).slideToggle(180);
~~~

### Exercise 2: Show a message after all cards fade out

**Solution:**

~~~js
$(".card").fadeOut(150).promise("fx").done(function () {
  $("#status").text("Cards hidden");
});
~~~

### Exercise 3: Remove waiting motion but let current animation finish

**Solution:**

~~~js
$("#notice").clearQueue("fx");
~~~

## Coding challenge: Make a repeated-click-safe notice

Each click on `#show-notice` should reset any old motion and show `#notice` for about two seconds before fading it out. Keep the motion duration at zero for reduced-motion users.

**Solved solution:**

~~~js
const prefersLessMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
const motionDuration = prefersLessMotion ? 0 : 180;

$("#show-notice").on("click", function () {
  $("#notice")
    .stop(true, false)
    .show(motionDuration)
    .delay(2000)
    .fadeOut(motionDuration);
});
~~~

## Common mistakes

- Calling `.clearQueue()` and expecting the active animation to stop.
- Using `.stop(true, true)` without deciding whether jumping to the current end state is correct.
- Building long queues from rapid clicks, then wondering why the UI responds late.
- Calling `.dequeue()` without a matching custom queue or a clear reason.
- Making motion the only signal that an item is open or closed.

## Key takeaways

- Effects are normally queued per element; `.delay()` affects subsequent queue work.
- `.stop()`, `.clearQueue()`, and `.finish()` solve different problems.
- Use callbacks for a single animation and `.promise()` when waiting on a collection's queue.
- Keep interface state explicit and respect reduced-motion preferences.

| [Previous: Chapter 048 - Handle Events with Confidence](./048-handle-events-with-confidence.md) | [Course home](../README.md) | [Next: Chapter 050 - Complete DOM Insertion and Replacement](./050-complete-dom-insertion-and-replacement.md) |

## References

- [jQuery effects](https://api.jquery.com/category/effects/)
