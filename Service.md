## Introduction
A `service`-property describes how to automatically login or change the password for a websites. It also contains information about how to reset the password and where to register for an account. If may contain the following four optional properties:

* `login`
* `passwordChange` 
* `passwordReset` 
* `register` 

All these properties may contain the following properties:
* `url`: A human-friendly URL for starting the process.
* `maxTries`: The maximum number of attempts before the accounts is locked.
* `routines`: An array of routines, which should be executed to complete the process.

## Routine
A `routine`-object contains two properties:
* `type`: A string describing the routine type
* `instructions`: An array of `instruction`-objects. These contain the actual instructions that should be executed in order to complete the process.

### Login
The `routines`-array of the `login`-property may contain the following types of routines:
* `httpLoginRoutine`
* `htmlLoginRoutine`
* `javascriptLoginRoutine`
* `extendedJSLoginRoutine`

### Password change
* `httpPasswordChangeRoutine`
* `htmlPasswordChangeRoutine`
* `javascriptPasswordChangeRoutine`
* `extendedJSPasswordChangeRoutine`

### Password reset
TODO

### Register
TODO

## Instruction
There are four types of instructions:
* `get`
* `form`
* `javascript`
* `skip`

All instructions may contain the following properties:
* `assert`: The asserts that determine whether execution of the instruction was succesful or not. See heading 'Assert' below for more information.
* `frameUrl`: If the intructions should be executed in another frame than the top frame (for example, an SSO-iframe), this value should contain the URL of that frame.

### GET-instruction
A GET-instruction simply navigates to an URL. It is completed when the new page is fully loaded. If the URL of the current page as the one where should be navigated to, nothing happens.

### Form-instruction
A form-instruction fills in input-fields of a form-element and submits the form. It contains the following properties:
* `selector`: A CSS-selector for the form.
* `element`: An array of objects that consist of a 
  * `selector`: The CSS-selector of the input-field.
  * `value`: The value that should be placed in the input field. It should be placeholder that will be replaced by the applications. Currently allowed values are: `{{username}}`, `{{password}}`, `{{newPassword}}`, `{{2fa}}` and `{{pin}}`. 
* `script`: A string of JavaScript that will be executed to submit the form. Note that this will be only be used if this instruction is part of a ExtendedJS*Routine, otherwise the form is simply submitted by executing `submit()` on the form-element.

### Javascript-instruction
This type of instruction is only used by ExtendedJS*Routines. It contains a `script`-property, which should contain a string of JavaScript that will be executed.

### Skip-instruction
Ideally, the execution of an instruction will be followed by a page load (for example, when a form is submitted). While absence of page loads can be controlled by the assert (explained below), the `skip`-instruction can be used of there are multiple page loads between the pages where instructions should operate on. For example, if the webpage navigates to URL and immediately redirects to another URL. 

## Assert
Asserts are used to determine whether an instruction was succesful are not. The application should move to the next instruction if the assert is true. They are an optional attribute, where absence of asserts implies that that instruction doesn't need to be checked (thus assumed succesful). 
The last instruction of a routine may not be null, because this assert determines if the entire routine was succesful. There are seven types of asserts, which will be described below in order of preference. 
1. `cookie`: True if a cookie is present. 
2. `noCookie`: True if a cookie is not present.
3. `select`: True if an element is found the page.
4. `find`: True if a regex-pattern is found on the page.
5. `url`: True if the URL matches the URL in the assert.
6. `childMutation`: (Asynchronous). Waits until an element is added or removed to the subtree of an element.
7. `attributeMutation`: (Asynchronous). Waits until an attribute is added or removed to an element.

Most asserts may contain a `frameUrl`-property, which can be used if the assert should be executed in a different frame than its parent instruction. 

### Cookie
The `name`-property should contain the name of the cookie that should be present when logged in. The cookie should not be present before logging in and after logging out.

### NoCookie
The `name`-property should contain the name of the cookie that should be absent when logged in. The cookie should be present before logging in and after logging out.

### Select
The `selector`-property should contain the CSS-selector of the element that should be present when logged in. The element should not be present before logging in and after logging out.
Behaviour of this type of assert can be further controlled with the following properties:
* `minOccurs`: The number of times that this element should be found at minimum on the page.
* `maxOccurs`: The number of times that this element should be found at maximum on the page.
At least one of these should be in the assert. An often found pattern is either have `minOccurs: 1` or `maxOccurs: 1` (and the other undefined), meaning that the element respectively should be present or absent.

### Find
The `expression`-property should contain the regex-pattern that should be found on the page when logged in. The pattern should evaluate to true before logging in and after logging out. The selector element should be a CSS-selector of the element on which innerHTML is called. The string that is produced will be tested for the pattern.
Behaviour of this type of assert can be further controlled with the following properties:
* `minOccurs`: The number of times that this pattern should be found at minimum on the page.
* `maxOccurs`: The number of times that this pattern should be found at maximum on the page.
At least one of these should be in the assert. An often found pattern is either have `minOccurs: 1` or `maxOccurs: 1` (and the other undefined), meaning that the pattern respectively should be present or absent.

### URL
Detect whether the pages navigated to a certain URL. This type of assert is not preferred as it may give trouble with redirect-URLs. Futerhermore, it does not work well for veryfying whether a user is logged in or nor, as it only works on one URL. 

### ChildMutation
This assert is based on a [MutationObserver](https://developer.mozilla.org/nl/docs/Web/API/MutationObserver). It will start observing a node BEFORE the instruction starts and return when a mutation takes place that matches the constraints OR when the timeout happens. 
It contains the following properties:
* `selector`: The element that should be observed.
* `addedNodes`: An array of CSS-selectors that will be matched against the addedNodes-array in the mutation.
* `removedNodes`: An array of CSS-selectors that will be matched against the removedNodes-array in the mutation.

### AttributeMutation
This assert is based on a [MutationObserver](https://developer.mozilla.org/nl/docs/Web/API/MutationObserver). It will start observing a node BEFORE the instruction starts and return when a mutation takes place that matches the constraints OR when the timeout happens. 
It contains the following properties:
* `selector`: The element that should be observed.
* `attributeName`: The name of the attribute that should be observed, e.g. `class`.
* `addedAttributes`: A string that should be present in the current attribute string of the element, but absent in the `oldAttribute` value of the mutation.
* `removedAttributes`: A string that should be present in the `oldAttribute` value of the mutation, but present in the current attribute string of the element.



