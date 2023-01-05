# Git
Set repo-level user:
```bash
git config user.name "2blo"
git config user.email 2blo.dev@gmail.com
```

Change commit author (note that there is both an author tag and the author line in the commit description)
```bash
git commit --amend --author="2blo <2blo.dev@gmail.com>"
```
The PR will persist the old author, delete the PR (haven't found a way yet), or `rebase -i` drop the commit and `push --force`. Note that the previous author will still appear in `insights --> pulse`, for up to 1 month (?).

# Editor settings:
Autocomplete tailwind anywhere - add to vscode `settings.json`:
```json
  "tailwindCSS.experimental.classRegex": [
    "\"([^\"]*)" // "..."
  ]
```

# NextJs
## [Rendering](https://nextjs.org/learn/foundations/how-nextjs-works/rendering)
- fetch data with `useEffect()` --> client side render: [learn Nextjs](https://nextjs.org/learn/foundations/how-nextjs-works/rendering) (but use Tanstack query).
- "Every page is prerendered by default"
- SSR: generate html for EACH request
- hydration: attach event handlers to buttons
- "opt to SSR pages with `getServerSideProps`"
- SSR + CDN caching, fast for the second user. Cache control header: `Cache-Control: max-age=<seconds>`, (wont refresh after <seconds> unless a user comes?)

## [CDN / Cache](https://blog.ah.technology/deep-dive-into-ssg-ssr-and-how-a-cdn-and-http-caching-can-increase-your-performance-by-10x-471cd18e7b0e)
- CSS + JS assets that is put on CDN has infinite `max-age`, but you want to update it when you redeploy. Done by hashing the asset "name/url". Does not work for normal pages since we want to use the same url.
- `max-age` in browser, `s-maxage` in CDN. dont use big `max-age` since the user's content cannot be force updated (I guess it is not an issue for new users). `s-maxage` will be guaranteed to run periodically, so you can update for users that had a long `max-age`.
- `stale-while-revalidate=59`: no / short `max-age` -> slow SSR, but with `stale-while-revalidate=59` you get the stale while it is rendering (dont care about rendered), so it is like `ISR` in nextjs. However, if the cache is `59 sec` or older, we will wait for SSR.
- Vercel has static caching by default, no custom headers needed. Cannot bypass caching (I assume it is too expensive otherwise)
- Vercel uses `max-age=0` and `must-revalidate` by default (can change in `vercel.json`), to control cache in 1 single place?
- `ISR` vs cache-control headers: ISR has global cache, so if one region has a cache miss, it can reuse a non-stale cache that was recently rendered on behalf of another region.
- In nextjs, you can [manually revalidate](https://nextjs.org/docs/basic-features/data-fetching/incremental-static-regeneration#using-on-demand-revalidation) a page (without waiting for a user), with e.g a webhook to your api:

## [Edge](https://vercel.com/docs/concepts/edge-network/overview)
- Vercel puts edge functions and "static files" (cached SSG content?) on the edge (CDN).
- static files is in every CDN location, but functions only in some.
-Edge functions are the same as serverless functions except closer to the user.

when to use what:
[good demos](https://theodorusclarence.com/blog/nextjs-fetch-method)
- SSR - ~ecommerce page~ - only reason to use is SEO, prefer SSG + client side fetching for speed.
- SSG - blog - static or does not update often "headless CMS", renders once on build time?
- CSR - just text from source code(?) - no, that is still SSG, its e.g `useEffect()`.
- SWR - client side fetching - works nice with SSG. Does not use caching though.
- ISR - incremental static regeneration - SSG but rebuild periodically, for nextJS: on nav, get pre-rendered, start render for next person.

## SWR and react query
SWR
- can cache.
-
 
Query
- can cache
- [nice](https://youtu.be/8JdGeV21ZNA?t=329) for handling succes, load, error state for mutation syncing with client and server.

## Routing
- `pages/api/x` are used by clients [docs](https://nextjs.org/docs/api-routes/introduction).
- `pages/server/x` are used by middleware etc: [docs](https://nextjs.org/docs/api-reference/next/server).
- tRPC has nothing do do with routing, it just lets your client query the backend API in a type safe way. You still route with nextjs using `pages/your_page.tsx` and `Link` components: [t3 trpc docs](https://create.t3.gg/en/usage/trpc#comparison-to-a-nextjs-api-endpoint).

## Props
- `getStaticProps` on a fixed path will use SSG, generated on build
- `getStaticProps` + `getStaticPaths` on a dynamic route `pages/blogs/[id].ts` will do the same. "use when data comes from other place like DB or headless CMS", what if all the data is static HTML/images from your "repo"? It does not matter, we run at build time anyway. If the path is not dynamic, just use `getStaticProps`. This will be done by default for pages that dont need outside data.
- You can use [local file api cache](https://github.com/vercel/examples/blob/main/solutions/reuse-responses/pages/%5Bid%5D.tsx) to not have to make the same api request in both `getStaticPaths` and `getStaticProps`.

## Middleware
- runs between request and return of static content. Middleware can be e.g auth, for t3: error if not authed. I guess you could do it in your javascript, but then you need to redo it explicitly in each file.
- Based on personal info in cookie, like language, country, group, redirect to personalized page.

# CMS
- CMS - frontend + content coupled, like Wordpress.
- headless CMS, just content stored somewhere, behind an API that you can use on multiple clients.

# [Next 13](https://youtu.be/__mSgDEOyv8?t=402)
- api/ instead of pages/
- getStaticParams instead of ...Paths
- "use-client"
- next useRouter.refresh
- [do not upgrade yet](https://github.com/t3-oss/create-t3-app/blob/362e9fbd737bad8168b564dcdaf6a2cd2d70b1db/www/src/pages/en/faq.md#why-are-we-using-pages-and-not-app-from-nextjs-13).