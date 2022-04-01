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