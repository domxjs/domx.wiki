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

Create a base DataElement class that stores its data in a global root state so it can sync between other data elements that are included in the DOM more than once.

This will also support including multiple instances of the same data element, e.g. user-1, user-2, and keep those state trees separate.

It should not require, but work with, the `StateChange` monad.


## Motivation
[motivation]: #motivation

Using the HTMLElements as data stores has many advantages, however, a limitation is that a data element can only be used in the DOM once. If data needs to be shared with different components, you would either have to pass the data down the tree or devise a way in code to update the data in a different location.

Also, if using more than one data element there is currently not a way to see the entire state tree. Being able to track a global / root state tree can be bennificial for debugging, rdt logging, and also enable caching patterns and state snapshopts.

## Acceptance Criteria
[acceptance-criteria]: #acceptance-criteria
 - [ ] Include multiple data elements of the same type in the DOM.
 - [ ] Support "instance" data storage (keep state trees separate for user.1 vs user.2).
 - [ ] Work with RDT logging.
 - [ ] Work with but not require the StateChange monad.
 - [ ] Include decorators but do not rely on decorators (include non-decorator support).
 - [ ] Removes any event listeners created when disconnected.


## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

### Basic Usage
```js
import {DataElement, customDataElement, dataProperty} from "@plotmap/DataElement";

@customDataElement("user-data")
class UserData extends DataElement {

    // state is the default data property
    // so tagging it with the decorator is only
    // needed if there are more than one
    @dataProperty()
    state = {};

    // can support more than one data property and set the change event name
    @dataProperty({changeEvent: "user-state-changed"})
    userState: {};
}
```
- `DataElement` hooks up events to sync data properties with RootState.
- `@customDataElement` registers the custom element and uses the name in the RootState tree.
- `@dataProperty` marks the property as one that holds state in the RootState tree.


Decorators are not required
```js
import {DataElement, customDataElements} from "@plotmap/DataElement";

class UserData extends DataElement {

    dataProperties = {
        state: { changeEvent: "state-changed" },
        userState: { changeEvent: "user-state-changed" }
    };

    state = {};
    userState = {};
}
customDataElements.define("user-data", UserData);
```

### Instance Data
The DataElement base class will look for a `stateId` property. If it exists it will
store the state data in its own slot in the root state tree.

```js
import {DataElement, customDataElement} from "@plotmap/DataElement";

@customDataElement("user")
class UserData extends DataElement {

    stateId;
}
```

This could also be defined by using the `customDataElement` decorator or a `stateId` decorator.
```js
import {DataElement, customDataElement, stateId} from "@plotmap/DataElement";

@customDataElement("user", {stateIdProperty: "userId"})
class UserData extends DataElement {

    @stateId()
    userId;
}
```

Or without a decorator
```js
class UserData extends DataElement {

    static stateIdProperty = "userId";

    userId;
}
customDataElements.define("user-data", UserData);
```

### Example of Benefits
There are many cases where it would be useful to include a DataElement in the DOM more than once.
Two common cases are for application wide configuration settings and data for the currently logged in user.

Here is an example sharing user instance data...
these two custom elements share the same user-data element
#### user-card
```js
@customElement("user-card")
class UserCard extends LitElement {

    @property({type:number})
    id;

    state = UserData.defaultState;

    render() {
        return html`
            <user-data user-id="${this.id}" @user-changed="${linkProp("user", "state")}"/>
            <div>${this.state.userName}</div>
        `;
    }
}
```

#### user-avatar
```js
@customElement("user-avatar")
class UserCard extends LitElement {

    @property({type:number})
    id;
    
    state = UserData.defaultState;
    
    render() {
        return html`
            <user-data user-id="${this.id}" @user-changed="${linkProp("user", "state")}"/>
            <div>${this.state.userName}</div>
        `;
    }
}
```



## Implementation Details
[implementation-details]: #implementation-details


### Registration Algorythm
Override connected callback
```js
class DataElement extends EventMap(HTMLElement) {
    connectedCallback() [
        super.connectedCallback();
         // 1. Check for state in RootState
         RootState.get(this)
    ]
}
```



### StateChange Update
Will need to update how `StateChange` gets its metadata.
Currently `StateChange` gets its metadata from options in the constructor or `of` lifting function.
This will need to be modified.
```js
class StateChange {
    constructor(property, changeEvent) {
        const { prop, changeEventName} = this.constructor.stateOptions ||
            {prop: "state", changeEventName: "state-changed"};
        
        if (!prop || !changeEventName) {
            throw new Error("stateOptions prop and changeEventName must both be defined.");
        }
    }
}
```
If using the `DataElement` approach this may need to be different if supporting more than one dataProperty
```js
StateChange.of(this, {property: "state", changeEvent: "state-changed"});
// or
StateChange.of(this, "state");
// would look for
element[stateName]
element[`${stateName}ChangeEvent`] = "state-changed"
```


### React Dev Tools
Work out ways this could work.
 - Storing a pointer to every data element that is currently connected in the DOM
 along with its state path.
 - Storing off the global events and state paths for each DataElement currently connected in the DOM.
```js
// example code...
```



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
  - How to re-hydrate the individual data elements when being updated from React Dev Tools
- What dependencies need to be resolved before implementation?


## Future possibilities
[future-possibilities]: #future-possibilities

- What features are dependent on this feature?
- List any out of scope ideas.

