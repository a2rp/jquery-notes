# Chapter 052 - Work with Forms and Serialized Data

| [Previous: Chapter 051 - Store and Read Element Data](./051-store-and-read-element-data.md) | [Course home](../README.md) | [Next: Chapter 053 - Configure and Diagnose AJAX Requests](./053-configure-and-diagnose-ajax-requests.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 006, 014-015, and 026-028  
**Core idea:** Form methods read values from controls; serialization turns eligible named controls into request-ready data. Client-side checks improve usability, but the server must validate every submitted value.

## Read and write form values

`.val()` reads the first matched control's value and sets the value for all matched controls. For checkboxes and multi-select elements, setting an array selects matching values.

~~~js
const email = $("#email").val().trim();
$("#email").val("learner@example.test");

const $topics = $("#topics");
$topics.val(["html", "css"]);
~~~

Read checked values by filtering controls that are currently selected:

~~~js
const selectedTags = $("input[name='tag']:checked")
  .map(function () { return this.value; })
  .get();
~~~

## Which controls are serialized?

`.serialize()` and `.serializeArray()` include successful controls: controls generally need a `name`, must not be disabled, and checkboxes/radios must be checked. Unnamed buttons and unchecked checkboxes are not submitted as values.

~~~html
<form id="profile-form">
  <label>Name <input name="name" value="Asha"></label>
  <label><input type="checkbox" name="updates" value="yes" checked> Updates</label>
  <input type="checkbox" name="beta" value="yes">
  <input name="temporary" value="ignored" disabled>
</form>
~~~

Serialize the form as a URL-encoded string:

~~~js
const encodedForm = $("#profile-form").serialize();
// Example shape: name=Asha&updates=yes
~~~

For structured data, `.serializeArray()` returns an array of `{ name, value }` objects:

~~~js
const entries = $("#profile-form").serializeArray();
console.log(entries);
// [{ name: "name", value: "Asha" }, { name: "updates", value: "yes" }]
~~~

Repeated names produce repeated entries. Convert them deliberately if the application needs arrays:

~~~js
const tagValues = $("input[name='tag']:checked")
  .map(function () { return { name: "tag", value: this.value }; })
  .get();
~~~

## Build query parameters

`$.param()` encodes an object or array into a query-string representation. Prefer passing data objects directly to `$.get()` or `$.ajax()` when possible; that avoids manual concatenation.

~~~js
const query = $.param({ search: "red shoes", page: 2 });
// search=red%20shoes&page=2 (encoding details may vary)

$.get("/api/products", { search: "red shoes", page: 2 });
~~~

Do not put secrets in query strings. URLs can be stored in history and logs. Use a suitable request method and server-side access controls for sensitive operations.

## Submit a form asynchronously

Prevent the normal navigation, serialize the form, show pending state, and handle both outcomes.

~~~js
$("#contact-form").on("submit", function (event) {
  event.preventDefault();

  const $form = $(this);
  const $submit = $form.find("[type='submit']").prop("disabled", true);
  $("#form-status").text("Sending…");

  $.ajax({
    url: $form.attr("action"),
    method: $form.attr("method") || "POST",
    data: $form.serialize(),
    dataType: "json"
  })
    .done(function () { $("#form-status").text("Message sent."); })
    .fail(function () { $("#form-status").text("Could not send the message."); })
    .always(function () { $submit.prop("disabled", false); });
});
~~~

For file inputs, ordinary form serialization does not upload file bytes. Use `FormData` and configure the request to preserve its multipart body:

~~~js
const formData = new FormData(document.getElementById("upload-form"));

$.ajax({
  url: "/api/upload",
  method: "POST",
  data: formData,
  processData: false,
  contentType: false
});
~~~

## Quick questions with solved answers

1. **Why must controls have a `name` to be included in form serialization?** Names become the submitted keys.
2. **Does `.serialize()` include unchecked checkboxes?** No; unchecked checkboxes are not successful controls.
3. **Which method returns name/value objects?** `.serializeArray()`.
4. **Can `.serialize()` upload a chosen file?** No; use `FormData` for file bytes.
5. **Is client-side validation sufficient for security?** No. The server must validate and authorize the submitted data.

## Exercises with solved answers

### Exercise 1: Collect a search form

Serialize `#search-form` and send it as GET data to `/api/search`.

**Solution:**

~~~js
$.get("/api/search", $("#search-form").serialize());
~~~

### Exercise 2: Read selected checkbox values

**Solution:**

~~~js
const selected = $("input[name='feature']:checked")
  .map(function () { return this.value; })
  .get();
~~~

### Exercise 3: Set several select options

**Solution:**

~~~js
$("#interests").val(["music", "travel"]);
~~~

## Coding challenge: Submit a feedback form

Submit `#feedback-form` without navigation. Disable its submit button while sending, display a success/error message, and restore the button in either case.

**Solved solution:**

~~~js
$("#feedback-form").on("submit", function (event) {
  event.preventDefault();

  const $form = $(this);
  const $button = $form.find("[type='submit']");
  $button.prop("disabled", true);
  $("#feedback-status").text("Sending feedback…");

  $.post("/api/feedback", $form.serialize())
    .done(function () {
      $("#feedback-status").text("Thank you for your feedback.");
      $form[0].reset();
    })
    .fail(function () {
      $("#feedback-status").text("Feedback was not sent. Please try again.");
    })
    .always(function () {
      $button.prop("disabled", false);
    });
});
~~~

## Common mistakes

- Forgetting `name` attributes and wondering why fields are absent from serialized data.
- Assuming unchecked checkboxes, disabled controls, or file bytes are included.
- Manually concatenating values into query strings without encoding.
- Treating client validation as a replacement for server validation.
- Failing to show a pending state or re-enable a button after request failure.

## Key takeaways

- `.val()` reads and sets live control values; arrays can select multiple options or checkboxes.
- `.serialize()` returns encoded form data; `.serializeArray()` returns name/value entries.
- Successful controls need names and must be eligible for submission.
- Use `FormData` for file uploads and always validate submitted data on the server.

| [Previous: Chapter 051 - Store and Read Element Data](./051-store-and-read-element-data.md) | [Course home](../README.md) | [Next: Chapter 053 - Configure and Diagnose AJAX Requests](./053-configure-and-diagnose-ajax-requests.md) |

## References

- [jQuery serialize](https://api.jquery.com/serialize/)
