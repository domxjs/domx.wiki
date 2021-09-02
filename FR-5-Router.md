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

Implement a routing using custom elements.


## Motivation
[motivation]: #motivation

Routing can be difficult since the History API only provides us with very basic methods for updating or replacing the current URL.

Since this is a core aspect of many web applications, it would be nice to have a
router that utilizes the browser platform where it can and provide
for the majority of common client side routing concerns.

### Acceptance Critera
[acceptance-criteria]: #acceptance-criteria
 - [ ] Uses a custom element to define a route
 - [ ] When a route matches it can optionally create an HTML element to insert into the DOM
 - [ ] A route pattern should support tokens to exract data from the url and provide the data to the HTML element upon creation
 - [ ] The default behavior would be to insert the element after the route element
 - [ ] Elements should be able to be appended to the body
 - [ ] Elements should be able to use a specified DOM node to append to
 - [ ] There should be a way to import lazy modules when a route is activated
 - [ ] Events should be triggered on route activation and inactiviation so that custom behavior can be inserted
 - [ ] A route should provide a "tail" so it can be fed to other routes to enable sub routing.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation


```js
class AppRoutes extends LitElement {
    render() {
        return html`
            <domx-route
                pattern="/users"
                element="user-list"
                append-to="body"
            >
            <domx-route
                pattern="/users/:userId"
                element="user-page"
                append-to="#user-list-user-container"
                @route-active="${this.userPageRouteActive}"
            ></domx-route>
            <div id="user-list-user-container"></div>
        `;
    }

    userPageRouteActive(event) {
        // import lazy modules if needed
        import("../user-page");

        // the element would be created with route data as attributes
        // in this case there would be a "userId" attribute added
        const element = event.detail.element;

        // the element that triggered the route if available
        const trigger = event.detail.trigger;

        // stops route from appending the element
        // so custom behaviors such as animation can be applied
        event.stopPropagation(); 
    }
}
```

### Properties
- path - the URL path used to match against. The dfault is current page URL (the window.location.pathname)
- pattern - the path to match against; accepts wildcards /path/:wildcard/path/:wildcard2 
- element - the element to create, not required 
- append-to - can be "body" or a query selector used against the closest root node. The default is to append the element after the route element itself.
- tail - read-only – The part of path NOT consumed by pattern (added as a routePath attribute on the element created). 

### Events
- route-active – receives the created element and can call stopPropagation() to override insertion behavior / add animation. Should also receive the source element / link that caused the route to match. This is where a dynamic import can also be called if lazy loading a module. 
- route-inactive – behaves the same as route-active 

### Notes
**QueryParams** - 
Any element needing query params can just use `new URL(window.location.href).searchParams`.

**Navigating back / closing an element** - 
Can use window.history.back()


### Helper Methods
In cases where the URL needs to be updated based on things such as tab navigation,
there will be helper methods available.
- pushUrl(url) - uses push state to push the URL on the history stack
- replace(url) - uses replace state to replace the current history item (for inner page navigation such as tabs)
- replaceUrlParams(params) - adds/removes parameters from the URL to match the ones provided.

Anytime the URL is updated using push/replace a "location-changed' event will be fired so other code can react to it if necessary  



## Implementation Details
[implementation-details]: #implementation-details

The router will set up a global dom click handler to test for links. If a link is one that matches a route, then route handling will occur and .preventDefault() will be called so the browser does not navigate to the page. 

Connected/disconnected callbacks will be used to keep track of all active routes.

**Element caching** -
Elements are hidden when inactive, when a route re-activates it will compare the routeParams to see if the element should be destroyed and re-created or just added back to the DOM.

If a route is removed from the dom, any active/inactive element will also be removed 

**Route data** - 
When creating an element all route data (I.e. /path/:data1) will be added as attributes to the element, as well as the "routePath" attribute which will come from the tail of the route 

**Sub routes** -
If a subroute matches, the parent element will not be hidden 

Example:
- Parent - /users 
- Child - /users/:userId 

The parent route is still active so nothing should happen with its element.
There may be use cases where something else is desired that need to be identified. 



## Drawbacks
[drawbacks]: #drawbacks

There are other solutions available such as navigo so this is not neccessary.
But this would provide a better pattern using Custom Elements.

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
  - None
- List any out of scope ideas.
  - A restamp property and firing "element-hidden" or "element-visible" events on the created element itself 

