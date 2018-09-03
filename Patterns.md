# Introduction
This page contains some commonly found patterns that are found when constructing PPDs. 

## Simulating user input
Sometimes, it is not possible to submit a form until the website has detected that the user has changed an input field. This seems to be the case with the React and Angular and can be fixed by manually emitting input-events.
For React this might works:

`let ev = new Event('input', { bubbles: true , simulated: true }); document.querySelector('#element').dispatchEvent(ev)`

And for Angular:

`let ev = new Event('input', { bubbles: true }); document.querySelector('#element').dispatchEvent(ev)`

More testing for different versions might be needed. Also see [1] and [2].
Angular and React also often need asynchronous asserts (childMutation or attributeMutation) because things may get loaded after the native page load has occured.

## References
[1] https://stackoverflow.com/questions/23892547/what-is-the-best-way-to-trigger-onchange-event-in-react-js

[2] https://stackoverflow.com/questions/40894637/how-to-programmatically-fill-input-elements-built-with-react

