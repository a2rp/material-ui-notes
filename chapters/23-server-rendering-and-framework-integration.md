# 23 — Server rendering and framework integration

Server-side rendering (SSR) sends HTML for the first page view and then React takes over in the browser. Static site generation (SSG) builds HTML ahead of time. Both can improve first render and sharing, but styling must be integrated correctly to avoid a flash of unstyled content.

## What must match

The server and browser need compatible markup, theme settings, and style generation. With Emotion, the server must collect the CSS for the rendered page and send it with the HTML. A fresh Emotion cache is generally created for each server request; the client uses the matching cache configuration. Reusing a global request cache can leak styles between requests or produce incorrect output.

## Use framework-specific MUI integration

For Next.js, use the official `@mui/material-nextjs` integration that matches your router and Next.js major version. The package path is version-specific (for example, App Router and Pages Router use different exports). Do not copy an integration path from a different Next.js major without checking the current guide.

A simplified App Router layout shape is:

```jsx
import { AppRouterCacheProvider } from '@mui/material-nextjs/v15-appRouter';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <AppRouterCacheProvider>
          {children}
        </AppRouterCacheProvider>
      </body>
    </html>
  );
}
```

Replace `v15-appRouter` with the export documented for your installed Next.js version. Add `ThemeProvider` in the framework's recommended client boundary when your theme requires client-side context. Keep the provider placement aligned with the official integration instructions.

For a custom SSR server, follow the MUI server-rendering guide: create the Emotion cache, render the React tree with that cache and theme, extract critical CSS, and include it in the HTML response. Use the same cache key and configuration on server and client.

## Avoid hydration mismatches

A hydration mismatch happens when the HTML rendered on the server differs from the browser's first render. Common causes include reading `window` during server rendering, random values, timezone differences, current time, or viewport queries that cannot be known on the server.

- Render deterministic initial content.
- Avoid using browser-only APIs during server rendering.
- Configure MUI `useMediaQuery` according to the SSR guide if it affects initial markup.
- Use CSS for responsive appearance when possible.
- Ensure server and client use the same theme and locale.

## Server and client components

Frameworks such as Next.js distinguish server and client components. Components that use React state, event handlers, browser APIs, or client-only hooks belong in a client boundary. Keep static content server-rendered where appropriate, and isolate interactive widgets instead of making the entire tree client-only without reason.

## Fonts and CSS layers

Use the framework's font optimization guidance when available. If combining MUI with CSS Modules, Tailwind, or plain CSS, review the MUI integration options such as CSS layers so your intended styles win predictably.

## Exercises

1. What problem does the SSR cache provider solve for streamed Next.js output?
2. Name two causes of hydration mismatch.
3. Why does the `@mui/material-nextjs` import path need to match the Next.js major/router?
4. Which work belongs in a client component?

### Answers

1. It collects generated MUI CSS and places styles in the correct part of streamed HTML so content is styled as it arrives.
2. Random values, browser-only APIs, timezone or current-time differences, and server/client viewport differences are examples.
3. The package exposes router- and framework-version-specific integration helpers; mismatches may use the wrong runtime behavior or export.
4. Work requiring state, event handlers, browser APIs, or client-only hooks belongs behind a client boundary.

## Challenge: SSR-ready themed page

Add MUI to a Next.js app. Follow the matching official integration, provide a shared theme, render a page with a responsive layout, and verify there is no visible unstyled flash or hydration warning.

### One possible solution outline

Install `@mui/material`, Emotion packages, and `@mui/material-nextjs`. Choose App Router or Pages Router based on the project, then copy the current matching integration recipe. Place the cache provider where the guide specifies, share the same theme, and use CSS breakpoints for appearance. Run a production build and inspect the browser console and first load. Record the exact Next.js/MUI versions in the project notes.

## Key points

- SSR needs correct style collection and hydration, not just server-generated HTML.
- Use the official integration for the exact framework version and router.
- Keep initial server and client renders deterministic.
- Use CSS for visual responsiveness; handle interactive behavior in client boundaries.

## References

- [Next.js integration](https://mui.com/material-ui/integrations/nextjs/)
- [Server rendering](https://mui.com/material-ui/guides/server-rendering/)
- [useMediaQuery SSR](https://mui.com/material-ui/react-use-media-query/#server-side-rendering)
