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