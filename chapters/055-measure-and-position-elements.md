# Chapter 055 - Measure and Position Elements

| [Previous: Chapter 054 - Coordinate Asynchronous Work](./054-coordinate-asynchronous-work.md) | [Course home](../README.md) | [Next: Chapter 056 - Use jQuery Utilities and Collections](./056-use-jquery-utilities-and-collections.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 019-020 and 042  
**Core idea:** jQuery dimensions distinguish the content box, padding, border, and margin. Position methods answer different coordinate questions; choose based on the reference point you need.

## Width and height families

For an element with content width 200px, padding 10px, border 2px, and margin 5px on each side:

- `.width()` returns content width: 200.
- `.innerWidth()` includes padding: 220.
- `.outerWidth()` includes padding and border: 224.
- `.outerWidth(true)` also includes margins: 234.

The vertical methods follow the same pattern.

~~~js
const contentWidth = $("#card").width();
const paddedWidth = $("#card").innerWidth();
const borderedWidth = $("#card").outerWidth();
const fullWidth = $("#card").outerWidth(true);

const contentHeight = $("#card").height();
const paddedHeight = $("#card").innerHeight();
~~~

Setter calls accept a number or value. A numeric value is interpreted as pixels.

~~~js
$("#preview").width(320).height(180);
$(".tile").width(function (index) { return 120 + index * 10; });
~~~

These methods measure rendered layout. CSS `box-sizing`, scrollbar behavior, and browser layout can affect the number you see. Do not repeatedly read and write dimensions in a tight loop; batch reads before writes to avoid layout thrashing.

## Position versus offset

`.offset()` reads or sets an element's position relative to the document. `.position()` reads the element's position relative to its offset parent. `.offsetParent()` returns the positioned ancestor used as that reference.

~~~js
const documentPosition = $("#badge").offset();
const parentPosition = $("#badge").position();
const $positioningAncestor = $("#badge").offsetParent();

console.log(documentPosition.top, documentPosition.left);
~~~

Use `.offset()` for a document-level coordinate. Use `.position()` when aligning an element within its positioning container.

## Read and set scroll position

`.scrollTop()` and `.scrollLeft()` get or set the current scroll amount of an element. They are useful for scroll containers and document navigation.

~~~js
const verticalScroll = $("#message-list").scrollTop();
$("#message-list").scrollTop(0); // scroll the container to its top

const horizontalScroll = $("#timeline").scrollLeft();
$("#timeline").scrollLeft(250);
~~~

Scroll the page to a target using its document offset:

~~~js
const top = $("#chapter-4").offset().top;
$("html, body").animate({ scrollTop: top }, 250);
~~~

For new interfaces, consider native scrolling APIs and reduced-motion preferences when animation is not needed.

## Hidden elements and measurement timing

An element with `display: none` does not have ordinary rendered dimensions to measure. Measure after it is made visible, or redesign the layout so the measurement is available without showing a hidden panel to users. Measuring immediately after a style change may force layout; perform such reads sparingly.

~~~js
$("#drawer").prop("hidden", false);
const drawerHeight = $("#drawer").outerHeight();
~~~

For responsive layouts, avoid assuming a fixed pixel size will remain correct after fonts load, images decode, or the viewport changes.

## Quick questions with solved answers

1. **Which width includes padding but not borders?** `.innerWidth()`.
2. **Which width includes margin?** `.outerWidth(true)`.
3. **Which position is document-relative?** `.offset()`.
4. **Which position is relative to the offset parent?** `.position()`.
5. **Which method reports the relevant positioned ancestor?** `.offsetParent()`.

## Exercises with solved answers

### Exercise 1: Measure the total card footprint

**Solution:**

~~~js
const footprint = $("#card").outerWidth(true);
~~~

### Exercise 2: Scroll a list to its beginning

**Solution:**

~~~js
$("#results").scrollTop(0);
~~~

### Exercise 3: Compare document and parent coordinates

**Solution:**

~~~js
const $marker = $("#marker");
const documentTop = $marker.offset().top;
const parentTop = $marker.position().top;
~~~

## Coding challenge: Keep a scroll-to-top control accurate

Show `#back-to-top` after the page scrolls more than 400 pixels, hide it otherwise, and scroll smoothly to the top when activated. Respect reduced motion.

**Solved solution:**

~~~js
const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

$(window).on("scroll.backToTop", function () {
  $("#back-to-top").prop("hidden", $(window).scrollTop() <= 400);
});

$("#back-to-top").on("click", function () {
  if (reduceMotion) {
    window.scrollTo(0, 0);
  } else {
    $("html, body").animate({ scrollTop: 0 }, 250);
  }
});
~~~

## Common mistakes

- Comparing `.width()` and `.outerWidth()` without accounting for padding and borders.
- Using `.offset()` where a parent-relative coordinate is required.
- Measuring an element before it is rendered or after asynchronous content changes its size.
- Reading and writing layout repeatedly in a loop, causing avoidable reflows.
- Depending on fixed pixel measurements for responsive behavior.

## Key takeaways

- Choose width and height methods according to which box layers should be included.
- `.offset()` is document-relative; `.position()` is offset-parent-relative.
- Scroll methods read and set scroll coordinates for elements.
- Measure after layout is ready and keep responsive behavior in mind.

| [Previous: Chapter 054 - Coordinate Asynchronous Work](./054-coordinate-asynchronous-work.md) | [Course home](../README.md) | [Next: Chapter 056 - Use jQuery Utilities and Collections](./056-use-jquery-utilities-and-collections.md) |

## References

- [jQuery dimensions](https://api.jquery.com/category/dimensions/)
