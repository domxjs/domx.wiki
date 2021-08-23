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

**Much of this has now transferred to [FR 2 DataElement](FR-2-DataElement) - RootState is still valid but much more paired down - needs a rewrite**

Create a `RootState` module that can be used to sync state between data elements that are included in the DOM more than once.


## Motivation
[motivation]: #motivation

This feature was started as a way to share data between data elements which evolved into
[FR 2 DataElement](FR-2-DataElement).

A RootState is required to implement a base DataElement class to be able to store data accross data elements.

## Acceptance Criteria
[acceptance-criteria]: #acceptance-criteria
 - [ ] Set and get global state data.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

### Basic Usage
To capture and expose the root state a `get` and `set` method will be available
```js
// Should this just be a state string?
// Leaning towards this since the set method is cleaner.
RootState.get("todos-data.state");
RootState.get("user-data.user.1234");
RootState.set("user-data.user.1234", {/**/});
// Or 
RootState.get("user-data", "user", "1234");
RootState.set("user-data", "user", "1234", {}); // - last property is state
//
RootState.get() // would return the full root tree
RootState.set({}) // would set the full root tree
```

## Implementation Details
[implementation-details]: #implementation-details


### Example Code
This won't work but should provide an idea.
```js
const rootState = {};

RootState.get = (key) => {
    const value = key.split(".").reduce((prop, state) => {
        return state ? state[prop] : null;
    }, rootState);

    return value;
};

RootState.set = (key, state) => {
    let currentState = rootState;
    key.split(".").forEach((prop) => {
        currentState = currentState[prop] || {};
    });
    currentState = state;
};
```

### Example state tree
```js
let state = {
    "users-data": {
        state: { }
    },
    // instance data
    "user-data": {
        state: {
            1234: {},
            2345: {}
        }
    },
    // instance data with named state property
    "item-data": {
        items: {
            1234: {}
        }
    }
};

// example using the todo app data
let state = {
    "todo-data": {
        state: {
            todoItems: [],
            doneItems: [],
            images: {
                isLoading: false,
                urls: []
            }
        }
    }
};
```


## Drawbacks
[drawbacks]: #drawbacks

- Extra complexity.


## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

- Why is this design the best in the space of possible designs?
  - It supports all possible state structures supporting data elements.
- What other designs have been considered and what is the rationale for not choosing them?
- What is the impact of not doing this?


## Unresolved questions
[unresolved-questions]: #unresolved-questions

- What questions need to be answered before implementation?
- What dependencies need to be resolved before implementation?


## Future possibilities
[future-possibilities]: #future-possibilities

- What features are dependent on this feature?
  - [FR 2 DataElement](FR-2-DataElement)
- List any out of scope ideas.
  - Caching data

