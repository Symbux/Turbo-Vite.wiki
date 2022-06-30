The Turbo Vite plugin boasts SSR as it's core objective, which it does well; thanks to Vite. With the default functionality available in the plugin, you can do all of the steps, that I find hard when setting up SSR and additionally all of the internal routing can be done for you.

## How does it work?

* You would start by creating your application using the built in Vite dev server (launched when Turbo is in dev mode).
* Once you are happy with your application, you can then change Turbo to prod mode, which will, when started, start the compilation of a client and server bundle.
* The server bundle is what is executed by the Turbo engine (Vite), and the client bundle is what is executed by the browser.
* The server will generate the output HTML of the page you want to visit, and push it to the browser, where the client bundle will take over and "hydrate" the application, so it's reactive.
* Server side rendering uses various techniques under the hood, and is fairly fast and efficient (thanks to Vite).

## Can it slow my app down?

The short answer is yes, it can. If you have 100 people all hit your website at the same time, the system will need to generate 100 versions of that page to then send to the browser. This of course may and could incur issues in your main API including slowness in the API response time, and even request hanging.

As of now, there are some future plans already defined, which offer the ability to run the server-side rendering as part of fibres, this is something that is an absolute must in the future, to keep large scale applications running fast, we can then automatically scale the fibres as needed for your load.

## Future plans

* Add fibre support for server side rendering.
* Add better router path reading support.
* Allow overrides and custom functionality for the auto ssr routing.
* Allow version hashing to make sure compilation is only done automatically when a change is detected.
* Offer some built-in caching, using decorators that allow a user to define an endpoint as a non-dynamic and cacheable endpoint.