## Table of Contents
[Summary](#summary) \
[Motivation](#motivation) \
[Acceptance Criteria](#acceptance-criteria) \
[Guide-level explanation](#guide-level-explanation) \
[Implementation Details](#implementation-details) \
[Drawbacks](#drawbacks) \
[Rationale and Alternatives](#rationale-and-alternatives) \
[Unresolved Questions](#unresolved-questions) \
[Future Possibilities](#future-possibilities)


## Summary
[summary]: #summary

Simplify the use case of using a state property other than the default: `state`.


## Motivation
[motivation]: #motivation

It is cumbersome to use a state property other than state since it requires providing
a the property name and change event name for each usage. This also makes it hard and
potentially error prone if ever changing that properties name.

### Acceptance Critera
[acceptance-criteria]: #acceptance-criteria
 - [ ] Add an option to pass a string as the property name to change
 - [ ] Derrive the change event name from either the static dataProperties definition
 or default to `${propName}-changed`;


## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

### Simple example
This will use the user property as the state property
and trigger a "user-changed" event during dispatch.
```js
StateChange.of(this, "user")
    .next(addUser)
    .dispatch();
```

### Using dataProperties
The dispatch method here will trigger the "user-state-changed" event from
dataProperties.
```js
class UserData extends HTMLElement {
    static dataProperties = {
        "user": {
            changeEvent: "user-state-changed"
        }
    };

    addNewUser(user) {
        StateChange.of(this, "user")
            .next(addUser)
            .dispatch(); 
    }
}
```


## Implementation Details
[implementation-details]: #implementation-details

### Proposed event name lookup
Using the last suggestion from above...
```js
const constructor = (element, options) => {
    // if options is a string then look up
    const changeEvent = element.constructor.dataProperties?.["userData"]?.changeEvent || 
        options.changeEvent;
    // otherwise tack on "-changed"
    // if options is an object, proceed as normal
}
```

### Initial Thoughts



## Drawbacks
[drawbacks]: #drawbacks

Deriving the change event name can seem like magic and using dataProperties
can be seen as overhead. However, this is a fairly declaritive way
and utilizes the same declaration as proposed with DataElements.


## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

Currently `StateChange` gets its metadata from options in the constructor or `of` lifting function.

Using `StateChange.of(this)` will still work but not be ideal for a non-default property.
```js
// here there is no property defined
StateChange.of(this, SomeDataElement.dataProperties.state);

// this is too manual and require updating multiple bits if changing the state property
StateChange.of(this, {
    property: "state",
    changeEvent: "state-changed"
});

// this may work; the changeEvent would be derrived here tacking on "-changed"
// but this may be awkward if using a state property such as
// "userData" since the ideal event name would be "user-data-changed"
StateChange.of(this, "user");

// a final solution would be if passing a string such as "userData"
// have state change look up element.constructor.dataProperties["userData"].changeEvent
// then fall back to "userData-changed" if not found.
```

## Unresolved questions
[unresolved-questions]: #unresolved-questions

None


## Future possibilities
[future-possibilities]: #future-possibilities

None

