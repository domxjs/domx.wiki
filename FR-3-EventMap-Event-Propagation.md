## Table of Contents
[Summary](#summary) \
[Motivation](#motivation) \
[Acceptance Criteria](#acceptance-criteria) \
[Guide-level explanation](#guide-level-explanation) \
[Implementation Details](#implementation-details) \
[Drawbacks](#drawbacks) \
[Unresolved Questions](#unresolved-questions) \


## Summary
[summary]: #summary

Allow a user to change how the `EventMap` handles stopping event propagation.


## Motivation
[motivation]: #motivation

Currently the `EventMap` calls `stopPropagation()` on every handled event.
There are cases when either this is not desirable or when `stopImmediatePropagation()`
is more appropriate.

### Acceptance Critera
[acceptance-criteria]: #acceptance-criteria
 - [ ] User cas change each event handlers behavior to either `stopPropagation`, `stopImmediatePropagation` or neither
 - [ ] User should be able to set this property for the entire class.
 - [ ] The default should still be to use `stopPropagation` for the entire class.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

```js
@eventsListenAt("window", {stopImmediatePropagation: true})
class SomeDataElement extends EventMap(HTMLElement) {
    
    static eventsStopImmediatePropagation = true;
    static eventsStopPropagation = true;

    @event("some-dom-event", { stopImmediatePropagation: true})
    someDomEvent() {
    }
}
```
The default behavior remains the same which is to stopPropagation.
The above code details how a user can now change that to be false or use
stopImmediatePropagation. And can do this for the entire class as well 
as individual events.



## Implementation Details
[implementation-details]: #implementation-details

The parsing of events will need to include the two new properties per handler:
stopPropagation and stopImmediatePropagation.

Event level definitions will replace the class level definition.



## Drawbacks
[drawbacks]: #drawbacks

None


## Unresolved questions
[unresolved-questions]: #unresolved-questions

None

