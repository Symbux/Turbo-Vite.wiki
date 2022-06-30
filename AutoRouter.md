The auto router module of the plugin is essentially a micro turbo controller for the HTTP API, that given an array of paths will then automatically forward them to the vite provider's `handleRequest` method. Now it does nothing special, other than this.

For authentication and more in-depth functionality you will need to hand code this, see [SSR Routing](SsrRouting) to see how to do this.
