### Serivce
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

