

## Router Fallout [Review]
[ ] Manually test all features

[ ] Logging
Provide logging for things such as events being hooked up and data properties too?
Doesn't EventMap use Logger?

[ ] Document `this.dispatchChange(prop, change);`


[ ] Decorator update
Move decorators to a separate file
Update decorator documentation to mention typescript

[ ] Add a middleware.ts to DataElement for event logging and RDT

[ ] Switch rdt logging to be el.stateId.stateProp (over el.stateProp.stateId)

[ ] Router unit tests


[ ] After Router Done
Update all packages
	DataElement.dispatchChange
Update Router diagram to match any changes
	Remove root route mention
	RouteData - addRoute => can trigger change if route matches


## Future Features

[ ] Route element caching - design is in place

[ ] Route Not Found
404's - when a match is not found, the router will dispatch a route-not-found event that
the user can intercept and call event.preventDefault() and handle the route.
Also, can create an element:
```
<domx-route-not-found .parentRoute element="not-found-page" append-to="" /> 
```
It will be removed from the dom on window@location-changed
.parentRoute is for use with subrouting so a not found can be handled more locally

[ ] Use import maps to support automatically calling named imports for lazy loading






## API pattern 
- Create a class that can make requests 
- Could supplement sendRequest (and perhaps MockServer) 
- Would create a class for each base URL 
- Server caching: https://swr.vercel.app/ 
- MockServer element?! 
- sendRequest()?!

