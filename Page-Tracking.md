Page tracking gets loaded by default when the package gets loaded into the nuxt instance. 

Here's a shorten example of the export function for the plugin.

````
export default function (context, inject) {
  const { app, store, $config } = context

  if (Vue.$segment) {
    inject('segment', Vue.$segment)
  }
  startPageTracking(app, $config)
}
````
The `startPageTracking` method loads in the `page.track` calls.

## The Router

Inside the `startPageTracking` method we hook into the `app.router` and from here we push a page event whenever the route changes.

````
app.router.afterEach((to, from) => {
  // Push the page call.
})
````

### Page Event
The page call is the standard `page` event which is part of the segment methods. 

In this we pass the category of the page for the first parameter, the second the parameter is the "page name" and the third parameter is the properties that are passed along with the page event.

### Track Event
We also push a track event along with every page call, this is called `Page Viewed` and passed over a lot of the same data.