# Chapter 005 - Select Page Elements

| Previous: [Chapter 004 - Read jQuery Syntax](./004-read-jquery-syntax.md) | [Course home](../README.md) | Next: [Chapter 006 - Respond to Page Events](./006-respond-to-page-events.md) |

**Section:** Foundations, selectors, and events  
**Prerequisites:** CSS selectors and basic jQuery syntax  
**Core idea:** jQuery selectors use familiar CSS patterns to find one or many elements. Select narrowly enough to express intent, then confirm the result when debugging.

## 1. Select by tag, class, and ID

~~~js
$("p");                 // all paragraphs
$(".card");             // all elements with class card
$("#page-title");       // the element with ID page-title
~~~

An ID should be unique in a well-formed page. Class selectors are appropriate for reusable groups.

## 2. Combine selectors

~~~js
$("h1, h2");                 // every h1 and h2
$(".card.featured");         // one element with both classes
$("main .card");             // card descendants inside main
$("main > .card");            // direct card children of main
$("nav a.active");            // active links inside nav
~~~

Whitespace means descendant. `>` means direct child. A comma groups independent selectors.

## 3. Match attributes

~~~js
$("input[name='email']");          // exact attribute value
$("a[target='_blank']");            // links opening a new context
$("input[required]");               // controls with a required attribute
$("img[alt]");                      // images that have an alt attribute
~~~

Attribute selectors help find elements by semantic HTML properties rather than brittle positions.

## 4. Select form controls

Common form selectors include:

~~~js
$("input");
$("input:checked");
$("input:disabled");
$("input:enabled");
$("input:focus");
$("input[type='email']");
$("select option:selected");
~~~

For new code, precise standard CSS selectors such as `input[type="email"]` are often easier to understand and can be reused in CSS. jQuery-specific form filters can help in existing code, but test behavior against the version in the project.

## 5. Select by position and state

~~~js
$("li:first");             // first matching li in the selection context
$("li:last");              // last matching li
$("tr:even");              // even zero-based positions in jQuery's filter model
$("tr:odd");               // odd positions
$("li:eq(2)");             // element at zero-based index 2
$("p:contains('Note')");   // paragraphs whose text contains Note
~~~

Position filters can be confusing because some use zero-based positions. Prefer explicit classes or `.eq(index)` when the intent is clearer.

## 6. Scope selections for clarity

Instead of searching the whole document repeatedly, select a container and then find children within it:

~~~js
const $card = $("#profile-card");
const $saveButton = $card.find(".save-button");
const $fields = $card.find("input, textarea");
~~~

This keeps the query scoped to the relevant component and reduces the risk of changing a similarly named element elsewhere.

## 7. Check what matched

~~~js
const $emailFields = $("input[type='email']");
console.log("Found fields:", $emailFields.length);
~~~

If the count is zero, verify spelling, capitalization, element timing, and whether the element is inside an iframe or shadow tree (ordinary document queries do not cross those boundaries automatically).

## Selector safety and escaping

Avoid constructing selectors from arbitrary untrusted strings. If a value is user-controlled, prefer selecting from a known container and comparing values, or use a carefully escaped identifier. Better yet, use stable data attributes designed for the task:

~~~html
<button data-action="save" type="button">Save</button>
~~~

~~~js
$("[data-action='save']").on("click", saveForm);
~~~

## Quick questions with answers

1. **How do you select every element with class `notice`?** `$(".notice")`.
2. **How do you select an input named `phone`?** `$("input[name='phone']")`.
3. **What does `main > p` match?** Paragraphs that are direct children of `main`.
4. **What does `.length` tell you?** How many elements are in the selected collection.

## Exercises with solved answers

### Exercise 1: find internal navigation links

Select all links inside the element with ID `site-nav`.

**Solution:**

~~~js
$("#site-nav a");
~~~

### Exercise 2: find required email controls

Select all email inputs that have a `required` attribute.

**Solution:**

~~~js
$("input[type='email'][required]");
~~~

### Exercise 3: select the third list item

Select the item at index 2 from `#steps li`.

**Solution:**

~~~js
$("#steps li").eq(2);
~~~

## Coding challenge: build a scoped selector helper

Given a page with multiple cards, select only the buttons inside `#account-card`, add class `account-action`, and log the number found.

**Solved solution:**

~~~js
const $accountActions = $("#account-card").find("button");
$accountActions.addClass("account-action");
console.log("Account buttons:", $accountActions.length);
~~~

## Key takeaways

- jQuery selector strings are based mostly on CSS selector patterns.
- IDs target a unique element; classes target reusable groups.
- Scope selections with `.find()` to keep component code clear.
- Use `.length` and browser inspection to debug unexpected matches.

| Previous: [Chapter 004 - Read jQuery Syntax](./004-read-jquery-syntax.md) | [Course home](../README.md) | Next: [Chapter 006 - Respond to Page Events](./006-respond-to-page-events.md) |

## References

- [jQuery selectors](https://api.jquery.com/category/selectors/)
