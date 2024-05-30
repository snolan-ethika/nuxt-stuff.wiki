**UPDATE**: Fixed this with https://github.com/snolan-ethika/nuxt-stuff/commit/55292f3f73cfa4cb766d1c2064103a951f91f6b4

So I noticed that when using "router.options.ts" the middleware is not firing off as expected. If the "router.options.ts" file is in play, I'm curious if the "nuxt.config.ts" file needs to obtain the "routeRules" that points to each route and it's dependent middleware?


If I want to provide "definePageMeta" middleware within a page, it seems that when using "router.options.ts" it doesn't play well. But with the dynamic routing scenario (e.g. pages directory), this will now fire off as expected. I could be missing something, but from what I've tested with a couple different scenarios, doesn't seem to work...