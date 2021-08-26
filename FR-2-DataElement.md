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
    @dataProperty({changeEvent: "user-changed"})
    user: {};
}
```
- `DataElement` hooks up events to sync data properties with RootState.
- `@customDataElement` registers the custom element and uses the name in the RootState tree.
- `@dataProperty` marks the property as one that holds state in the RootState tree.


Decorators are not required
```js
import {DataElement, customDataElements} from "@plotmap/DataElement";

class UserData extends DataElement {

    static dataProperties = {
        state: { changeEvent: "state-changed" },
        user: { changeEvent: "user-changed" }
    };

    state = {};
    user = {};
}
customDataElements.define("user-data", UserData);
```

### Instance Data
The DataElement base class will look for a `stateId` property. If it exists it will
store the state data in its own slot in the root state tree.

```js
import {DataElement, customDataElement} from "@plotmap/DataElement";

@customDataElement("user-data")
class UserData extends DataElement {

    stateId;
}
```

This could also be defined by using the `customDataElement` decorator or a `stateId` decorator.
```js
import {DataElement, customDataElement, stateId} from "@plotmap/DataElement";

@customDataElement("user-data", {stateIdProperty: "userId"})
class UserData extends DataElement {

    // may be preferred but causes an extra import
    @stateId() // naming stateId, dataId, instanceId, dataInstanceId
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

### Registering a DataElement
```js
@customDataElement("some-data-element")
class SomeDataElement { /*...*/ }
// or
customDataElements.define("some-data-element", SomeDataElement);

// registeres the custom element
customElements.define("some-data-element", SomeDataElement);
// and adds a __elementName property to the constructor
class SomeDataElement {
    static __elementName: "some-data-element"
}
```

### Registration Algorythm - [REVIEW]
Override connected callback
```js
const stateRefs = {};
class DataElement extends EventMap(HTMLElement) {
    connectedCallback() [
        super.connectedCallback();
        /**
         * Determine the stateIdProperty and the current stateId value
         * 
         * for each dataProperty need to record: statePath and change event
         * // create this from the static property
         * dataProperties = {
         *    ...dataProperties.state,
         *    statePath: "elementName.propertyName.{stateId}"
         * }
         * 
         * Middleware will have the dataProperties, elementName, and element
         */

        // keep track of who is using state for each state path
        stateRefs[statePath] = stateRefs[statePath] ? stateRefs[statePath]+1 : 0;
        // decrease the ref count on disconnect and if 0 then delete the item from RootState

         // for each dataProperty set the initial state
         RootState.get(this)
         // if this is null then use the state property
         // on this element and set it in RootState
         // would need to do this for every data property.

         // Hook up global and local events (see below)
    ]
}
```
**Local Event**
e.g. Listen to "state-change" on the element itself.
Handler:
If NOT event.detail.isSyncUpdate
Then:
    Set this elements state using RootState.set
    And trigger: "global-${changeEventName}" detail: {sourceElement:this}


**Global Event**
e.g. Listen to "global-state-change" on the window.
Handler:
If event.detail.sourceElement is not this element
Then:
    Set this elements state property using RootState.get
    And trigger: ${changeEventName} detail: {isSyncUpdate: true}

isSyncUpdate informs that we are just reseting the state for syncing purposes




### StateChange Update 
Currently `StateChange` gets its metadata from options in the constructor or `of` lifting function.

This may need to be modified.

The proposed addition above is to declare data properties using
```js
class SomeDataElement extends DataElement {
    static dataProperties: {
        state: {
            changeEvent: "state-changed"
        }
    }
}
```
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
#### Proposed event name lookup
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


### EventMap Update
The DataElement will need to set stopImmediatePropagation to true so that it can
handle the global synchronization updates and so that multiple instances of a DataElement
will not handle the same event.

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

This also allows for the DataElement to simply set the static eventsStopImmediatePropagation to true. 

Confirmed this does work with accessing a static property on a base class using
`element.constructor.staticProperty`.





### Middleware [REVIEW]
Will need middleware on ConnectedCallback, DisconnectedCallback, and when changing State.
Could this work with and without StateChange?

```js
interface DataElementMetaData {
    elementName: string,
    element: HTMLElement,
    dataProperties: Array
};

DataElement.useConnectedCallback = (meta:DataElementMetaData) => next => {};
DataElement.useDisconnectedCallback = (element:HTMLElement) => next => {};
```

### React Dev Tools [REVIEW]

```js
const connectedElements = [];

// withStateChange: true is the default
export const applyDataElementRdtLogging = ({withStateChange: true}) => {

    // first create the devToolsInstance. Use the page title?
    // Or use DataElementRdtLogger?

    DataElement.useConnectedCallback = meta => next => {
        connectedElements.push(meta);
        next();
    };

    DataElement.useConnectedCallback = element => next => {
        // remove element from connectedElements
        next();
    };

    // if withStateChange true
    StateChange.applyNextMiddleware(stateChange  => next => state:any => {
        const result = next(state);
        // stateChange.meta.property/changeEvent/element
        // with this should know what state to set globally
        // and send to dev tools
        hasDevTools() && logToDevTools(stateChange, next, result);
        return result;
    });

    // if withStateChange false
    // will want to add an event handler for "state-change"
    // then log that with "element-name.state-change"
    // this would have to be attached first and not stop propagation

    // to update RootState from dev tools
    // listener can then loop through all connectedElements
    // and set state on each using the changeEvent detail.isSyncUpdate = true
}
```


### Handle stateId Change
This may be out of scope and perhaps not neccessary, but this is an option on how to handle the stateId change.
```js
class DataElement extends HTMLElement {
    connectedCallback() {
        super.connectedCallback()
        connectedCallback(this);
    }
    disconnectedCallback() {
        super.disconnectedCallback();
        disconnectedCallback(this);
    }
    attributeChangedCallback(name, oldValue, newValue) {
        // call super first or last here?
        super.attributeChangedCallback(name, oldValue, newValue);
        if (this.constructor.stateIdProperty === name && this.constructor.dataProperties[name]) {
            disconnectedCallback(this);
            connectedCallback(this);
        }
    }
}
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

