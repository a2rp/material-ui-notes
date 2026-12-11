# 25 — Production readiness and maintenance

A polished demo is not automatically production-ready. A production interface needs reliable data handling, accessible behavior, safe configuration, and a plan for updates and failures.

## Keep dependencies and versions intentional

Use compatible versions of React, Material UI, Emotion, and optional MUI X packages. Keep the lockfile in version control so teammates and deployments install the same dependency graph. Review release notes before upgrades and test the app after a major version change.

```bash
npm ci
npm run build
```

Use the package manager and scripts configured by your project. `npm ci` is designed for repeatable installation from a lockfile; do not regenerate the lockfile casually in a deployment pipeline.

## Handle failures visibly

For API-driven pages, handle loading, empty, success, and error states. Use React error boundaries for render failures when appropriate. An error boundary does not catch every asynchronous or event-handler error; handle those in the relevant code paths and report actionable failures.

## Keep secrets on the server

A browser bundle is public. Never put API secrets, private keys, or privileged credentials in client environment variables or React source. Use a server endpoint for sensitive work and validate permissions on the server. Public configuration such as an API base URL may be exposed, but still should not be treated as a secret.

## Accessibility and responsive review

Before release:

- Test keyboard navigation and visible focus.
- Check labels, error associations, headings, and landmarks.
- Inspect color contrast in all schemes.
- Test narrow and wide screens, zoom, and long translated text.
- Verify dialogs, menus, and drawers can be operated and dismissed as expected.

## Performance and monitoring

Measure a production build. Check important routes on a slower device and connection. Use paging/virtualization for large data and optimize images/fonts. Log errors without exposing personal data or secrets. Monitor API failures and client-side crashes so you can see what users experience.

## Security and data handling

Validate user input on the server. Use established authentication and authorization mechanisms. Avoid rendering untrusted HTML. Decide what data may be logged and how long it should be retained. For sensitive actions, require permission checks on the server, not only hidden or disabled UI controls.

## Deployment checklist

1. Run automated tests and a production build.
2. Check environment configuration in the target environment.
3. Confirm API URLs and authentication flows without exposing credentials.
4. Test error, loading, and empty states.
5. Review accessibility and responsive behavior.
6. Deploy a preview or staged build, then monitor the release.

## Exercises

1. Why should a lockfile be committed?
2. Which errors are not caught by a React error boundary?
3. Is a variable in browser JavaScript safe for storing an API secret?
4. Name five checks before release.

### Answers

1. It lets developers and CI install the same resolved dependency versions consistently.
2. Errors in asynchronous callbacks, event handlers, and some server-side code are not caught by ordinary render error boundaries; handle those explicitly.
3. No. Values delivered to the browser can be inspected. Keep secrets on the server.
4. Tests/build, environment settings, API/auth flow, loading/error/empty states, accessibility, responsive layout, and monitoring are all useful checks.

## Challenge: release readiness review

Review a dashboard before publishing it. Make a checklist for data state handling, keyboard use, mobile layout, secrets, package versions, tests, and deployment monitoring. Record a pass/fail and fix each failure before release.

### One possible solution outline

Run `npm ci`, tests, and the production build. Inspect all routes at mobile and desktop widths. Use keyboard only and check focus, labels, and modal dismissal. Confirm client bundles contain no keys or credentials. Verify API errors produce an actionable alert and empty results produce an empty state. Deploy to a preview, exercise key actions, and review logs without including sensitive payloads.

## Key points

- Production readiness includes behavior, accessibility, security, and maintenance.
- Keep lockfiles and test version upgrades.
- Browser code is public; keep secrets on the server.
- Validate authorization and input on the server.
- Use preview releases and monitoring to catch real failures.

## References

- [Material UI supported platforms](https://mui.com/material-ui/getting-started/supported-platforms/)
- [Minimizing bundle size](https://mui.com/material-ui/guides/minimizing-bundle-size/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
