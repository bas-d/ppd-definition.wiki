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



