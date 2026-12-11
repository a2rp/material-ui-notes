# 99 — Exercises, challenges, and answers

Use this chapter as a final review. The earlier chapters also include their own exercises and answer sections directly after each lesson, so you can practice without leaving the topic.

## Quick review

1. **Install:** Which packages are needed for the default Material UI styling setup?
2. **Props:** What is the difference between a prop and state?
3. **Semantics:** How can a `Typography` look like a small heading but render as an `h1`?
4. **Layout:** Which components suit a vertical sequence, a centered page width, and responsive columns?
5. **Responsive:** Why is `sx` often better than `useMediaQuery` for a visual-only change?
6. **Styling:** When should a repeated `sx` pattern become a shared component or theme rule?
7. **Theme:** What does `ThemeProvider` do?
8. **Dark mode:** Why should a color-mode control handle an undefined initial mode?
9. **Actions:** What is the distinction between a button and a link?
10. **Forms:** Why is placeholder text not a replacement for a label?
11. **Data:** When is a table a better choice than cards?
12. **Data Grid:** Why does a Data Grid need a parent with a height?
13. **Navigation:** Why should navigation be built from links?
14. **Overlays:** Which overlay is best for a short action list?
15. **Feedback:** Which state should not be represented as an empty list?
16. **Pickers:** What is a date adapter used for?
17. **Accessibility:** What should happen to keyboard focus when a dialog closes?
18. **Localization:** What three parts are involved in a full RTL setup?
19. **State:** Why should arrays in React state be updated immutably?
20. **Performance:** Why should optimization start with measurement?
21. **SSR:** What does the MUI cache integration help with in server-rendered pages?
22. **Testing:** Why prefer role-and-label queries over generated CSS classes?
23. **Security:** Where should private API credentials live?
24. **Capstone:** Which values should be derived in the dashboard instead of stored twice?

## Answers

1. `@mui/material`, `@emotion/react`, and `@emotion/styled`. React and React DOM must also be present as peer dependencies.
2. Props are inputs from a parent; state is data a component owns that can change and trigger a render.
3. `<Typography variant="h6" component="h1">Page title</Typography>`.
4. `Stack` for a sequence, `Container` for centered width, and `Grid` for responsive columns.
5. CSS can update appearance without changing the React tree, which is simpler and avoids some SSR viewport mismatch issues.
6. When the same style is repeated and should stay consistent; centralize it to reduce drift.
7. It makes a theme available to descendant MUI components.
8. The scheme preference may not have resolved on the first render; guarding it avoids misleading controls and hydration issues.
9. A link navigates to a destination; a button performs an action.
10. A placeholder disappears after entry and often has poor contrast; a visible label identifies the field throughout the task.
11. A table is useful when users compare values across consistent columns and rows.
12. It needs dimensions to calculate the visible scrolling viewport.
13. Links provide native keyboard behavior, context-menu actions, and open-in-new-tab support.
14. A menu is appropriate for a short action list anchored to a trigger.
15. An error must be shown as an error, not as an empty list.
16. It connects a picker to a date library's value, parse, and format behavior.
17. Focus should return to the control that opened the dialog, unless the user intentionally moved to another context.
18. Set document direction, set `theme.direction`, and configure the style engine's RTL transformation.
19. Mutation changes the old state object in place and can prevent predictable rendering or affect shared references.
20. Measurement identifies actual bottlenecks and prevents wasted complexity.
21. It collects/injects styles so server-rendered MUI HTML arrives styled and hydrates consistently.
22. Roles and labels represent what users perceive; generated classes are private styling implementation details.
23. On the server, never in browser-delivered JavaScript or client environment variables.
24. Search-filtered rows and any calculated totals can be derived from the source rows and current filters.

## Final challenge: audit a small application

Audit a dashboard that uses MUI. Check these areas and write one improvement for each:

- Install and version compatibility.
- Semantic headings and landmarks.
- Keyboard-only operation and visible focus.
- Form labels and error explanations.
- Loading, error, empty, and populated states.
- Small-screen layout and zoom.
- Theme consistency and contrast in light/dark modes.
- Data Grid height, pagination, and keyboard behavior if present.
- Server/client style integration if rendered on the server.
- Production build, secrets, and monitoring.

### Sample answer

1. Pin compatible packages in the lockfile and use the current MUI integration for the app framework.
2. Use one `h1`, meaningful subheadings, and `main`/`nav` landmarks.
3. Tab through every control and ensure focus is visible; verify dialog focus return.
4. Label each field and show correction instructions next to invalid values.
5. Use explicit request states and do not confuse an API error with no records.
6. Stack controls on narrow screens, avoid horizontal overflow, and test at browser zoom.
7. Use theme tokens, check contrast, and inspect every surface and focus state in both schemes.
8. Give the grid a sized container, fetch large datasets by page, and test its keyboard interactions.
9. Follow the official cache provider recipe for the exact framework and version; check for unstyled flashes and hydration warnings.
10. Run tests and a production build, scan client assets for secrets, and monitor errors after deploy.

## Project reflection

Answer these in your own words:

- Which component did you reuse most, and why?
- What behavior did you choose to keep in CSS rather than React state?
- How did you make an error recoverable?
- Which accessibility check changed your design?
- What will you measure before optimizing?

There is no single correct response; a good answer connects a design choice to a user need and explains how you verified it.

## Completion checklist

You are ready to apply the course when you can:

- Install MUI and render a component.
- Compose reusable pages and responsive layouts.
- Style with `sx`, themes, and documented component APIs.
- Build and validate accessible forms and overlays.
- Display data with the appropriate component and state.
- Localize UI and configure RTL where needed.
- Test user behavior, integrate with your framework, and prepare a safe production build.

## References

- [Material UI documentation](https://mui.com/material-ui/)
- [MUI X documentation](https://mui.com/x/)
- [React documentation](https://react.dev/)
