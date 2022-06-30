The way the plugin is configured alongside the plugin, server side routing is slightly... different, so you would define your routes, as normal in your router with your application, the plugin will attempt to find and read your router file, and regex search for paths, in which it will generate an automatic controller route for within the Turbo engine.

The reason this is done using regex, is we can't import `.vue` files without needing a whole compiler, which we don't want to add to prevent complexity, this means though that if you have nested routes, you may need to do manually define your routing controller, you can of course when building the application, generate a router file if you so need, or just manually define them; but that is up to you.

## Manual SSR Routing

If you plan to manually define your own routes in a controller, which you can do simply like:

```typescript
import { Http } from '@symbux/turbo';
import { ViteProvider } from '@symbux/turbo-vite';
import { Inject } from '@symbux/injector';

@Http.Controller('/')
export default class WebController {
	@Inject() private vite!: ViteProvider;

	@Http.Get(['/', '/about', '/contact'])
	public async onPublicRoute(context: Http.Context): Promise<Http.Response> {
		return await this.vite.handleRequest(context);
	}
}
```

> Any routes not defined will not be routed and throw an error, so make sure all routes are covered, the auto router simply just generates them all into an array like the above and handles all of them.

### Authentication

But say you want to use normal HTTP authentication provided by the `@Auth` decorator, you can do so, by defining specific routes, in the recent version of Turbo, routes can now take an array of paths to handle, this means it makes it much easier to define public, admin, or logged in user routes. This means you can heavily control who sees what, but remember you will need to add the same logic in your web app.
