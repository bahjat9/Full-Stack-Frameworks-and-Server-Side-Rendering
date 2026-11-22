# Lab 1 – Notes

## 1. In which file are the `<html>` and `<body>` tags?
In `app/layout.tsx`, the root layout.

## 2. Which file renders the page at `/`?
`app/page.tsx`.

## 3. Which folder is for images and other static files, and how do you reference them?
The `public/` folder. Files there are served from the root URL, so `public/next.svg` is available at `/next.svg` (for example `<img src="/next.svg" />`).

## 4. What is `tsconfig.json` doing in your project?
It's the TypeScript configuration: compiler options (strict mode, JSX, module resolution), which files are included, and the `@/*` path alias.

## 5. What does `@/*` mean in `tsconfig.json`? Write an import that uses it.
It is an alias for the project root, so you don't need long relative paths like `../../`.
Example: `import { getMovies } from "@/lib/movies";`

## 6. What does `app/layout.tsx` import from `next/font/google`, and what does Next.js do with it at build time?
It imports the `Geist` and `Geist_Mono` fonts. At build time Next.js downloads the font files and serves them from our own app, so the browser makes no request to Google and the layout doesn't shift while fonts load.

## 7. What's the difference between `layout.tsx` and `page.tsx`?
`layout.tsx` wraps pages and is shared: it stays mounted when you navigate between its pages. `page.tsx` is the unique content of one route and is what makes the route accessible.

## 8. Where would you put a navbar that appears on every page?
In `app/layout.tsx`, inside `<body>`, above `{children}`.

## 9. What is `globals.css` for, and where is it imported?
It holds the global styles for the whole app and imports Tailwind CSS. It is imported in `app/layout.tsx`.

## 10. What is `AGENTS.md`, and does your app need it to run?
It's a file of instructions for AI coding agents, so they write up-to-date Next.js code. The app does not need it to run.

# Lab 2 – Notes

## 1. In the page source, are the movie titles present for /movies? For /movies-client? Why?
For /movies, yes: it is a Server Component, the server fetches the data and sends complete HTML. For /movies-client, no: the source only contains "Loading movies...". The data is fetched by useEffect, which only runs in the browser after the JavaScript has loaded.

## 2. Without force-dynamic, you run npm run build again tomorrow, then npm start. What does "Rendered at" show, and why?
It shows tomorrow's build time. The page is static: it is rendered once at build time, so the timestamp is the moment of the last build and never changes until the next build.

## 3. Give one situation where force-dynamic is still the right choice, and why.
When the page must always show fresh or per-request data, for example live stock prices, a live score or a page depending on the request (cookies, search params). A static page would show outdated data until the next build.

## 4. A classmate sees "[movies] rendered 6 movies" in the browser console and says the code runs in the browser. What do you answer, and how can you prove it?
It runs on the server. In development Next.js copies server logs into the browser console (marked "Server") as a debugging aid. Proof: the log appears in the terminal running Next.js on every request, the titles are in the HTML source, the page still shows the movies with JavaScript disabled, and in production (npm start) the log only appears in the terminal.

## 5. Which version would you choose for a public movie catalogue that changes once a week, and why?
The static server-rendered version (/movies without force-dynamic, or with ISR such as revalidate). The HTML is ready instantly for every visitor, titles are in the source so it is good for SEO, and since data changes only weekly we only need to rebuild or revalidate occasionally.

# Lab 3

## 1. NavLink uses usePathname, which only works in Client Components. Yet the page source of /movies/2 already contains aria-current="true". How?
A Client Component is not only rendered in the browser: Next.js also prerenders it to HTML on the server. During that server render, usePathname knows the URL of the page being rendered, so the aria-current attribute is already in the HTML sent to the browser.

## 2. Why does generateStaticParams return String(movie.id) and not movie.id? Why does /movies/42 give a 404 without running the page code?
Values in a URL are always strings, so Next.js requires the params returned by generateStaticParams to be strings (a number makes the build fail). With dynamicParams = false, only the ids returned by generateStaticParams exist: any other id, like 42, is rejected by Next.js with a 404 before the page code runs.

## 3. Why is the note kept between /movies and /movies/2, and lost when going through /about?
/movies and /movies/2 share app/movies/layout.tsx. When navigating between them with <Link>, only the page changes: the layout stays mounted and keeps its state. /about is outside the movies section, so the movies layout is unmounted and its state is lost. Coming back creates a new, empty layout.

## 4. In Part E step 4, where is the real error message, and why doesn't Next.js send it to the browser?
The real message is in the terminal running the server (the server logs). In production, Next.js replaces the message sent to the browser with a generic one and a digest, so that sensitive details (database errors, secrets, stack traces) are never exposed to visitors.

## 5. Under npm run dev, "Loading the movies..." appears on /movies/2, but not under npm start, while it still appears on /movies. Why?
npm run dev renders every page on every request, so every page waits for the 1-second getMovies and shows the loading state. Under npm start, /movies/2 is prerendered at build time (●): its HTML is ready, there is nothing to wait for. /movies is dynamic (ƒ, force-dynamic), so it is rendered on each request and the loading state shows during the 1-second wait.

# Lab 4, part 1

## 1. The 7 calls during the build. Why only one call per movie?
1 call to /api/movies for generateStaticParams, then 6 calls to /api/movies/:id, one per prerendered movie page (/movies was still force-dynamic, so not called at build). generateMetadata and the page both call getMovie with the same URL and options during the same render: Next.js memoizes fetch requests, so the second call reuses the result of the first one instead of calling the API again.

## 2. Where did MOVIES_API_KEY end up, who can read it, where should it be used?
It ended up in the prerendered HTML of the movie pages (.next/server/app/movies), not in the JavaScript. Anyone who opens a movie page can read it with View Source. A Client Component is also rendered on the server, where every .env.local variable exists. The key should only be used in a server-only module like lib/movies.ts, for example in the headers of the fetch to the API, and never rendered.

## 3. Why does Next.js refuse a function as a prop and a server-only import in a Client Component?
Props from a Server Component to a Client Component are serialized into the RSC payload, which is data sent to the browser. A function is code, it cannot be serialized, so it cannot cross the boundary. A server-only module (data layer with the API address, secrets, server APIs) would be bundled into the JavaScript sent to the browser if a Client Component used it. import "server-only" makes the build fail instead of leaking it.

# Lab 4, part 2

## Predictions (part E)
| Page | fetch option | Build output I expected | Real build output |
|---|---|---|---|
| /movies | next: { revalidate: 10 } | ○ with 10s | ○ /movies 10s 1y |
| /movies/[id] | cache: "force-cache" | ● | ● /movies/1 ... [+3 more paths] |

## 1. Strategy of each page
| Page | Strategy | Why |
|---|---|---|
| / | SSR (ƒ) with streaming | Live votes change all the time (no-store); Suspense sends the heading at once |
| /about | SSG (○) | Content never changes |
| /movies | ISR (○, 10s) | Public list that changes rarely: fast and good for SEO, refreshed at most every 10 s |
| /movies/[id] | SSG (●) | Movie details do not change: one HTML page per movie at build time (force-cache) |
| /movies-client | CSR | Comparison page: data fetched in the browser, no titles in the HTML, bad for SEO |

The force-dynamic trap: with export const dynamic = "force-dynamic", the build shows ƒ /movies, but the fetch still uses revalidate: 10, so the API is still called at most every 10 s and the data can be old.

## 2. The 8 calls after rm -rf .next/cache
/api/movies twice: once for generateStaticParams (force-cache) and once for the /movies page (revalidate: 10). The options are different, so they are two different cache entries. Then 6 calls to /api/movies/:id, one per movie page. The home page uses no-store and is rendered on request, so it does not call the API at build. /movies-client fetches in the browser.

## 3. Timings of the home page
- Without Suspense: first byte ≈ 2.5 s, total ≈ 2.5 s. Nothing is sent before both requests finish.
- With Suspense: first byte < 0.1 s, total ≈ 2.5 s. It improves the first byte: the heading and the fallback are streamed at once, but the data still takes 1 s + 1.5 s.
- With Promise.all: first byte < 0.1 s, total ≈ 1.5 s. It improves the total: the two requests run at the same time, so the wait is the longest one (1.5 s) instead of the sum.

## 4. When the API is down
| Page | What I see | Why |
|---|---|---|
| /movies | Still works | ISR: generated at build, the last good version is served |
| /movies/2 | Still works | SSG: the HTML was generated at build |
| / | Title and "Counting the votes...", then the error | SSR + streaming: the status 200 and the heading were already sent; the fetch fails on the server (terminal: ⨯ [TypeError: fetch failed]) |
| /movies-client | "Loading movies...", then "The movies could not be loaded" | CSR: the browser's fetch to the API fails |

A build with the API stopped fails, because generateStaticParams and the prerendered pages fetch the API during the build.