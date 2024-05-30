So I noticed that when using "router.options.ts" the middleware is not firing off as expected. If the "router.options.ts" file is in play, I'm curious if the "nuxt.config.ts" file needs to obtain the "routeRules" that points to each route and it's dependent middleware?


If I want to provide "definePageMeta" middleware within a page, it seems that when using "router.options.ts" it doesn't play well. But with the dynamic routing scenario (e.g. pages directory), this will now fire off as expected. I could be missing something, but from what I've tested with a couple different scenarios, doesn't seem to work...

Middleware NOT working with routing (vercel):

https://github.com/snolan-ethika/nuxt-stuff/assets/161505032/0c985d2d-7472-4873-a307-674350a29c8c

Middleware working with routing (localhost):

https://github.com/snolan-ethika/nuxt-stuff/assets/161505032/02b3ad54-6dbc-4771-ad16-0146c086af1c

