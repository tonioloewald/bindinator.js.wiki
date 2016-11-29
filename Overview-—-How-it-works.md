## How this all works

Bindinator treats registered (i.e. uniquely 'named') objects as observables without messing with them in any way. As long as you register an object and only interact with it using b8r's methods, the right things will happen. It follows you can pull an object from a service call, register it, and then pull it out and PUT it and everything will be copacetic.

Bindinator handles bindings by sticking global handlers for events at the document root and filtering them based on the hierarchy above the target of any event. It follows that if your page is at most 10 elements deep that the event handler has to examine at most 10 DOM nodes to handle any event. It doesn't need to query the DOM to do this. (Bindinator also sets all the events it handles to bubble so you can handle events more intuitively.)

Data-bindings are just event-bindings! When an object is registered, that's an event which is handled by finding anything bound to it and populating it with the right values. When a component is loaded, that's an event which is handled by populating it with any registered values we can find. When the user makes a change, that's an event which is handled by updating bound values.

And *all of this is literally written into the DOM* (e.g. when you bind variables, the relevant event handlers are inserted into the DOM for you). This means when you're trying to understand why something works the way it does (or isn't working) you can *look at the DOM* (or build tools to look at it for you) and see what's going on, where event handlers are, and where data is coming from.

Oh, and controllers, including view controllers, are *just registered objects*. You bind events to methods by name -- which means to a *named* object's *named* methods. It gets better -- because binding works this way, you can load controllers and the things they control out-of-order. A controller being registered is an event, which is handled by finding any messages sent to it *before it was loaded* and replaying them to it in order.

Finally, it's worth noting what b8r does *not* do. It doesn't create DOM nodes -- you write HTML, the browser parses it and makes DOM nodes the way God intended. *It doesn't examine the DOM for any reason other than to push out bound data*. It doesn't require controller methods to be available for the UI to be rendered and ready for action.

That's it -- the rest is merely implementation details.