# Chapter 047 - Build Precise jQuery Selectors

| [Previous: Chapter 046 - Attributes and Properties Quick Reference](./046-attributes-and-properties-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 048 - Handle Events with Confidence](./048-handle-events-with-confidence.md) |

**Section:** Advanced reference guides  
**Prerequisites:** Chapters 004-006, 030, and 039  
**Core idea:** A selector describes which elements you want. Start with familiar CSS selectors, then use jQuery's extra filters only when they make the intent clearer.

## 1. CSS selectors work inside jQuery

The `$()` function accepts many CSS selectors. A space means descendant; `>` means direct child; a comma combines selector groups.

~~~js
const $allButtons = $("button");
const $primaryButtons = $("button.primary");
const $menuLinks = $("nav > ul a");
const $fields = $("input, select, textarea");
~~~

Attribute selectors are useful for form controls and data attributes:

~~~js
const $required = $("[required]");
const $emailFields = $("input[type='email']");
const $saveAction = $("[data-action='save']");
~~~

## 2. jQuery filter selectors

jQuery supports a number of filters that are not ordinary CSS selectors. For example, `:visible` and `:hidden` ask about layout visibility; they do not mean that an element has a particular CSS class.

~~~js
const $visibleCards = $(".card:visible");
const $hiddenPanels = $(".panel:hidden");
const $firstRow = $("tbody tr:first");
const $lastRow = $("tbody tr:last");
~~~

For positional selection, collection methods are often easier to read than a long selector:

~~~js
const $thirdCard = $(".card").eq(2); // zero-based index
const $firstThree = $(".card").slice(0, 3);
const $evenIndexes = $(".card").even();
const $oddIndexes = $(".card").odd();
~~~

`:first` means the first element in the matched set; `:first-child` means an element that is the first child of its parent. Those are different questions.

## 3. Form-state selectors

Use a control's live state when checking what a person has selected or entered.

~~~js
const $checked = $("input:checked");
const $selectedOptions = $("option:selected");
const $enabledControls = $("input:enabled");
const $disabledControls = $("button:disabled");
~~~

Prefer the native state property when you need a single value in code:

~~~js
const agreed = $("#terms").prop("checked");
const chosenValue = $("#topic").val();
~~~

## 4. Filter an existing collection

Use `.filter()` and `.not()` when a selection needs a second, readable condition. `.is()` answers a yes/no question; `.has()` keeps matching parents that contain a matching descendant.

~~~js
const $cards = $(".card");
const $featured = $cards.filter(".featured");
const $ordinary = $cards.not(".featured");
const anyVisible = $cards.is(":visible");
const $withErrors = $cards.has(".error-message");
~~~

Function filters are useful when the condition is data-driven:

~~~js
const $longTitles = $(".title").filter(function () {
  return $(this).text().trim().length > 30;
});
~~~

## 5. Scope and escape dynamic values

Scope selectors to a component instead of searching the whole document. If an identifier comes from data, do not assume it is a safe selector fragment; use a data lookup or escape it with `$.escapeSelector()`.

~~~js
const $dialog = $("#account-dialog");
const $submit = $dialog.find("button[type='submit']");

const itemId = "item:42";
const $item = $("#" + $.escapeSelector(itemId));
~~~

For an arbitrary string, selecting by a data attribute can avoid composing an ID selector:

~~~js
const wantedId = "item:42";
const $matchingItem = $("[data-item-id]").filter(function () {
  return $(this).attr("data-item-id") === wantedId;
});
~~~

## Quick questions with solved answers

1. **What selects the third `.card` in a jQuery collection?** `$(".card").eq(2)`, because indexes start at zero.
2. **Does `:first` mean the same as `:first-child`?** No. One filters a matched set; the other checks a child's position among siblings.
3. **How do you check a checkbox's current state?** Read `.prop("checked")`.
4. **Why scope a query with `.find()`?** It limits the search to a component and reduces accidental matches elsewhere.

## Exercises with solved answers

### Exercise 1: Select required email fields

Given any form, select its required email inputs.

**Solution:**

~~~js
const $requiredEmails = $("form input[type='email'][required]");
~~~

### Exercise 2: Find cards with a checked choice

Select `.card` elements containing a checked checkbox.

**Solution:**

~~~js
const $chosenCards = $(".card").has("input[type='checkbox']:checked");
~~~

### Exercise 3: Select the final visible result

Select the last visible `.result` element.

**Solution:**

~~~js
const $lastVisibleResult = $(".result:visible").last();
~~~

## Coding challenge: Build a live matching list

Given `#filter`, `.product` elements, and a `.product-name` inside each product, show products whose names contain the typed text. Hide the others and show the number of matches in `#match-count`.

**Solved solution:**

~~~js
$("#filter").on("input", function () {
  const query = $(this).val().trim().toLowerCase();
  let matches = 0;

  $(".product").each(function () {
    const name = $(this).find(".product-name").text().toLowerCase();
    const isMatch = name.includes(query);
    $(this).toggle(isMatch);
    if (isMatch) matches += 1;
  });

  $("#match-count").text(matches + " matches");
});
~~~

## Common mistakes

- Using `:first` when the real goal is `:first-child`, or the reverse.
- Building a selector by concatenating unescaped user-provided text.
- Selecting globally when the component already provides a safe scope.
- Assuming `:visible` means “not marked hidden”; layout, ancestors, and CSS also affect visibility.
- Using a positional selector when a semantic class or `data-*` attribute would be more stable.

## Key takeaways

- CSS selectors handle most selection tasks; jQuery filters help narrow matched collections.
- Use `.eq()` and other collection methods when they make positional intent clear.
- Check live form state through `.prop()` or `.val()`.
- Scope queries and escape dynamic selector fragments.

| [Previous: Chapter 046 - Attributes and Properties Quick Reference](./046-attributes-and-properties-quick-reference.md) | [Course home](../README.md) | [Next: Chapter 048 - Handle Events with Confidence](./048-handle-events-with-confidence.md) |

## References

- [jQuery selectors](https://api.jquery.com/category/selectors/)
