# Chapter 057 - Set Up Current jQuery Projects

| [Previous: Chapter 056 - Use jQuery Utilities and Collections](./056-use-jquery-utilities-and-collections.md) | [Course home](../README.md) | [Next: Chapter 058 - Build and Test a Small jQuery Plugin](./058-build-and-test-a-small-jquery-plugin.md) |

**Section:** Complete API practice guides  
**Prerequisites:** Chapters 002-003, 029, and 053-054  
**Core idea:** Choose a supported library build that contains the APIs your project needs, load it before your own code, and test upgrades against the actual browser and plugin requirements.

## Load jQuery in a plain HTML project

For a small page, load the library before code that uses `$`. With `defer`, scripts run after HTML parsing and keep their document order.

~~~html
<script defer src="/vendor/jquery.min.js"></script>
<script defer src="/js/app.js"></script>
~~~

An explicit DOM-ready callback is useful when scripts may run before the document is ready:

~~~js
$(function () {
  $("#status").text("Page is ready");
});
~~~

Avoid loading multiple jQuery versions on the same page. They can overwrite global names and create plugin compatibility problems.

## Install through a package manager

In a project with a JavaScript package setup, install the library as a project dependency and import it through the bundler:

~~~sh
npm install jquery
~~~

~~~js
import $ from "jquery";

$(function () {
  $("#status").text("Module loaded");
});
~~~

Keep dependency versions in the project manifest and lockfile. Review updates in development before deploying them.

## Full and slim builds

Build variants do not contain identical features. A slim build is smaller but omits modules such as AJAX and effects; current slim builds also omit Deferred/callback and queue-related modules. If examples use `$.ajax()`, `.fadeIn()`, `$.Deferred()`, or queue methods, verify the chosen build includes those APIs. Use the full build when the project needs the omitted modules.

Do not assume a method exists just because another project used it. Confirm the dependency version and build that the page actually loads.

## Upgrade from jQuery 3 to 4

A major version may remove deprecated APIs or change edge-case behavior. Audit the project and third-party plugins before changing the version. Common removed helpers have straightforward native replacements:

~~~js
// Older helper -> native JavaScript
Array.isArray(value);          // instead of $.isArray(value)
JSON.parse(jsonText);          // instead of $.parseJSON(jsonText)
text.trim();                   // instead of $.trim(text)
Date.now();                    // instead of $.now()
~~~

Use `typeof`, `instanceof`, or a purpose-built type check instead of relying on a removed generic type helper. Replace boolean-only `.toggleClass(state)` usage with an explicit class and state, such as `.toggleClass("open", shouldOpen)`.

Test focus/blur ordering, form behavior, event plugins, and any code that depends on old browser support. An upgrade is complete only when the application and its plugins pass their relevant tests without compatibility warnings.

## Compatibility checklist

1. Identify every place where jQuery is loaded and make sure there is one intended version.
2. Confirm the project uses the correct full or slim build.
3. Search for deprecated APIs and replace them with supported alternatives.
4. Check each plugin's supported version range.
5. Test forms, keyboard focus, event delegation, effects, and AJAX error states.
6. Confirm the production build points at the same dependency version tested locally.

## Quick questions with solved answers

1. **What must load before `app.js` if it calls `$()`?** jQuery must load first.
2. **Is the slim build appropriate when the project uses `$.ajax()`?** No; select a build that includes AJAX.
3. **Why keep a lockfile?** It records the exact dependency resolution used by the project.
4. **Can every old plugin be assumed to work with a major-version upgrade?** No; verify its compatibility and test its behavior.

## Exercises with solved answers

### Exercise 1: Replace `$.trim()`

**Solution:**

~~~js
const cleaned = userInput.trim();
~~~

### Exercise 2: Replace `$.parseJSON()`

**Solution:**

~~~js
const settings = JSON.parse(settingsText);
~~~

### Exercise 3: Decide whether slim is suitable

A page uses `$.getJSON()` and `.slideDown()`. Which build family should it select?

**Solution:** Use a build that includes both AJAX and effects; the standard full build is the straightforward choice.

## Coding challenge: Create a dependency audit note

Write a small checklist function that receives the application's declared features and returns which build modules need to be checked. Include AJAX, effects, Deferred, and queue needs.

**Solved solution:**

~~~js
function auditJQueryBuild(features) {
  const checks = [];
  if (features.ajax) checks.push("Confirm AJAX module is included");
  if (features.effects) checks.push("Confirm effects module is included");
  if (features.deferred) checks.push("Confirm Deferred module is included");
  if (features.queues) checks.push("Confirm queue module is included");
  return checks;
}

const requiredChecks = auditJQueryBuild({
  ajax: true,
  effects: true,
  deferred: false,
  queues: false
});
console.log(requiredChecks);
~~~

## Common mistakes

- Loading application code before its jQuery dependency.
- Loading two versions and assuming plugins will use the intended one.
- Selecting a slim build without checking its excluded modules.
- Updating the version without reviewing removed APIs or plugin support.
- Testing a different dependency build locally than the one deployed.

## Key takeaways

- Load one intended jQuery build before code that depends on it.
- Package managers and lockfiles make dependency versions reproducible.
- Full and slim builds provide different modules; check actual feature needs.
- Treat major upgrades as compatibility work and verify application behavior.

| [Previous: Chapter 056 - Use jQuery Utilities and Collections](./056-use-jquery-utilities-and-collections.md) | [Course home](../README.md) | [Next: Chapter 058 - Build and Test a Small jQuery Plugin](./058-build-and-test-a-small-jquery-plugin.md) |

## References

- [jQuery download](https://jquery.com/download/)
