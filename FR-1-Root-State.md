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

Using the HTMLElements as data stores has many advantages, however, a limitation is that a data element can only be used in the dom once. If data needs to be shared with different components, you would either have to pass the data down the tree or devise a way in code to update the data in a different location.

Also, if using more than one data element there is currently not a way to see the entire state tree. Being able to track a global / root state tree can be bennificial for debugging, rdt logging, and also enable caching patterns and state snapshopts.

### Acceptance Critera
 - [ ] Include multiple data elements of the same type in the dom.
 - [ ] Support "instance" data storage (keep state trees separate for user.1 vs user.2)
 - [ ] Work with RDT logging
 - [ ] Work with but not require the StateChange monad.
 - [ ] Include decorators but do not rely on decorators (include non-decorator support)


## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

### Baisic Usage
Expected usage would be to use the `@stateName` decorator to declare the global state name.
```js
@stateName("todos")
class TodoData extends EventMap(HTMLElement) { }
```

State options can be passed to define the state property name and change event name.
This example shows the default values for `prop` and `changeEventName`.
```js
@stateName("todos", {
    prop: "state",
    changeEventName: "state-changed"
})
class TodoData extends EventMap(HTMLElement) { }
```

Decorators do not need to be used but would require a call to register the data element with `RootState`.
```js
class TodoData extends EventMap(HTMLElement) {
    static stateName = "todos";
    static stateOptions = {
        prop: "state",
        changeEventName: "state-changed"
    };
}
RootState.register(element);
```

And / or possibly
```js
class TodoData extends EventMap(HTMLElement) { }
RootState.define("todos", TodoData, stateOptions);
```

### Internal Usage
To capture and expose the root state a `get` and `set` method will be available
```js
RootState.get(element);
RootState.set(element, state);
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

