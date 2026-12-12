# Chapter 030 - Filter and Refine Selections

| [Previous: Chapter 029 - Avoid Dollar Sign Name Conflicts](./029-avoid-dollar-sign-name-conflicts.md) | [Course home](../README.md) | [Next: Chapter 031 - Review Core jQuery Concepts](./031-review-core-jquery-concepts.md) |

**Section:** Practice and review  
**Prerequisites:** Core jQuery syntax, selectors, and event handling  
**Core idea:** Filtering narrows a selection by state, index, selector, or callback. Use it to express precisely which elements should receive an action.

## Example 1

~~~js
const $visibleCards = $(".card").filter(":visible");
const $unfinished = $(".task").not(".done");
~~~

## Example 2

~~~js
const $first = $(".result").first();
const $third = $(".result").eq(2);
const $middle = $(".result").slice(1, 4);
~~~

## How to use this chapter

.filter(selector) keeps matches; .not(selector) excludes matches; .is(selector) returns a boolean for the first element; .first(), .last(), .eq(), and .slice() select by position.

- Try each prompt before looking at its solution.
- Run examples in a small page and inspect the browser console.
- Change the selector, data, or event to test your understanding.

## Common mistake

Don't confuse a method that returns a filtered jQuery collection with .is(), which returns true/false. Indexes are zero-based.

## Quick questions with answers

1. **Which method asks whether the first selected element matches a selector?** .is(selector).
2. **Which method selects indexes 1, 2, and 3?** .slice(1, 4).
3. **What is a good next step after reading?** Type the example, predict its result, then modify one part and explain the difference.

## Exercises with solved answers

### Exercise 1

From .product elements, keep products with data-stock='available'.

**Solution:**

~~~js
const $available = $(".product").filter("[data-stock='available']");
~~~

### Exercise 2

How can you confirm that you understood this topic instead of only recognizing its vocabulary?

**Solution:** Recreate one example without looking, run it, and explain why each selector and method is used.

### Exercise 3

What should you do if your result differs from your prediction?

**Solution:** Check the console, verify the HTML and selector, inspect the matched elements, and reduce the example until the mismatch is clear.

## Coding challenge: Show the number of visible .message items and add class visible-message only to those messages.

**Solved solution:**

~~~js
const $visible = $(".message").filter(":visible");
$("#message-count").text($visible.length);
$visible.addClass("visible-message");
~~~

## Key takeaways

- Filtering narrows a selection by state, index, selector, or callback. Use it to express precisely which elements should receive an action.
- Practice by predicting, running, changing, and explaining examples.
- Use the solved material to verify your reasoning, not to skip the attempt.

| [Previous: Chapter 029 - Avoid Dollar Sign Name Conflicts](./029-avoid-dollar-sign-name-conflicts.md) | [Course home](../README.md) | [Next: Chapter 031 - Review Core jQuery Concepts](./031-review-core-jquery-concepts.md) |

## References

- [jQuery filter](https://api.jquery.com/filter/)
