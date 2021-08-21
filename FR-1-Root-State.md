## Table of Contents
[Summary](#summary) \
[Motivation](#motivation) \
[Guide-level explanation](#guide-level-explanation) \
[Implementation Details](#implementation-details) \
[Drawbacks](#drawbacks) \
[Rationale and Alternatives](#rationale-and-alternatives) \
[Unresolved Questions](#unresolved-questions) \
[Future Possibilities](#future-possibilities)


## Summary
[summary]: #summary

Create a `RootState` module that can be used to sync state between data elements that are included in the DOM more than once.

This will also support including multiple instances of the same data element, e.g. user-1, user-2, and keep those state trees separate.

It should not require, but work with, the `StateChange` monad.


## Motivation
[motivation]: #motivation

Including a data element more than once.

Include multiple data elements of the same type in the dom.
Create a single root state tree.
Work well with RDT logging.



## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

```js
RootState.define("name", element, stateOptions);
RootState.get(element);
RootState.set(element, state);
@stateName("name", stateOptions)
```

## Implementation Details
[implementation-details]: #implementation-details

Will need to update how `StateChange` gets its metadata.



## Drawbacks
[drawbacks]: #drawbacks

It is important for the implementation to not add complexity to the simple data component pattern.


## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

- Why is this design the best in the space of possible designs?
- What other designs have been considered and what is the rationale for not choosing them?
- What is the impact of not doing this?


## Unresolved questions
[unresolved-questions]: #unresolved-questions

- What questions need to be answered before implementation?
- What dependencies need to be resolved before implementation?


## Future possibilities
[future-possibilities]: #future-possibilities

- What features are dependent on this feature?
- List any out of scope ideas.

