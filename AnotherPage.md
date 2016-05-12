another topic

## ALT:

100% FluxA true flux compliant library in a very small size. Actions are fire and forget, stores have no setters, you get constants, and Flux's single dispatcher.

###Server Side Rendering
lt comes with support for building Isomorphic JavaScript applications right out of the box.

###Snapshots
t any point in time you can take a snapshot of the entire application state and then reload it later. This opens the door for easier debugging, hot state reloading, and more.

###Terse
Do away with defining constants, building your own boilerplate dispatchers, and ugly switch statements.

Flexible Feel like ditching singletons, creating instances of each store, and passing them to your view? No problem. 
(Good or bad)? 

Forward Thinking Although optional, Alt is meant to work with ES2015 leveraging the new constructs and syntax for something powerful.


## Redux
If you’re coming from Flux, there is a single important difference you need to understand. Redux doesn’t have a Dispatcher or support many stores. Instead, there is just a single store with a single root reducing function. As your app grows, instead of adding stores, you split the root reducer into smaller reducers independently operating on the different parts of the state tree. This is exactly like there is just one root component in a React app, but it is composed out of many small components.
