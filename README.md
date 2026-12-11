# Material UI Notes

A complete beginner-friendly, hands-on course for building React interfaces with Material UI (MUI). It moves from installation and React foundations through reusable components, responsive layouts, accessibility, testing, and a capstone dashboard.

> **Course status:** Chapters 01–26, plus the examples and final practice chapters, contain lessons, worked examples, exercises, challenges, and answers. Each chapter keeps its own exercise answers beside the lesson; Chapter 99 adds a course-wide review.

## Who this course is for

These notes are for learners who know basic HTML and CSS and are starting React, as well as React developers who want a practical introduction to Material UI. You can follow the early chapters without prior experience with a component library. Basic JavaScript and familiarity with JSX will make the examples easier to follow.

## What you will learn

- Install Material UI and its styling dependencies in a React project.
- Compose components using props, children, slots, and reusable patterns.
- Build page layouts with Box, Stack, Container, and Grid.
- Style interfaces with the `sx` prop, responsive values, styled components, and theme overrides.
- Create accessible forms, navigation, dialogs, menus, data views, and feedback states.
- Configure themes, color schemes, localization, and right-to-left layouts.
- Integrate MUI X Data Grid and date/time pickers where a project needs them.
- Test, optimize, and prepare Material UI applications for production.

## How to study

1. Work through chapters 01–26 in order; each chapter will build on earlier ideas.
2. Run every code example in a small React app and change the props or data yourself.
3. Complete each chapter exercise before reading its answers immediately below; use Chapter 99 for the final review.
4. Check the official documentation when package APIs or version-specific setup differ from the examples.
5. Finish by building the capstone dashboard and testing it at mobile and desktop sizes.

## Chapter map

| Chapter | Topic |
| --- | --- |
| [01](chapters/01-prerequisites-and-installation.md) | Prerequisites and installation |
| [02](chapters/02-react-foundations-for-material-ui.md) | React foundations for Material UI |
| [03](chapters/03-components-props-and-composition.md) | Components, props, and composition |
| [04](chapters/04-typography-icons-and-content.md) | Typography, icons, and content |
| [05](chapters/05-layout-box-stack-container-and-grid.md) | Box, Stack, Container, and Grid layouts |
| [06](chapters/06-responsive-design-and-breakpoints.md) | Responsive design and breakpoints |
| [07](chapters/07-sx-prop-and-responsive-styling.md) | The `sx` prop and responsive styling |
| [08](chapters/08-styled-api-and-css-approaches.md) | The styled API and CSS approaches |
| [09](chapters/09-theme-palette-typography-and-design-tokens.md) | Theme, palette, typography, and design tokens |
| [10](chapters/10-dark-mode-and-css-variable-themes.md) | Dark mode and CSS variable themes |
| [11](chapters/11-buttons-links-and-user-actions.md) | Buttons, links, and user actions |
| [12](chapters/12-forms-inputs-and-validation.md) | Forms, inputs, and validation |
| [13](chapters/13-cards-lists-tables-and-data-display.md) | Cards, lists, tables, and data display |
| [14](chapters/14-mui-x-data-grid.md) | MUI X Data Grid |
| [15](chapters/15-navigation-and-application-shells.md) | Navigation and application shells |
| [16](chapters/16-dialogs-menus-popovers-and-drawers.md) | Dialogs, menus, popovers, and drawers |
| [17](chapters/17-alerts-snackbars-progress-and-feedback.md) | Alerts, snackbars, progress, and feedback |
| [18](chapters/18-date-and-time-pickers.md) | Date and time pickers |
| [19](chapters/19-accessibility-and-keyboard-navigation.md) | Accessibility and keyboard navigation |
| [20](chapters/20-localization-and-right-to-left-layout.md) | Localization and right-to-left layouts |
| [21](chapters/21-react-state-and-interactive-patterns.md) | React state and interactive patterns |
| [22](chapters/22-performance-and-bundle-size.md) | Performance and bundle size |
| [23](chapters/23-server-rendering-and-framework-integration.md) | Server rendering and framework integration |
| [24](chapters/24-testing-material-ui-components.md) | Testing Material UI components |
| [25](chapters/25-production-readiness-and-maintenance.md) | Production readiness and maintenance |
| [26](chapters/26-capstone-responsive-admin-dashboard.md) | Capstone: responsive admin dashboard |
| [98](chapters/98-code-examples-and-recipes.md) | Code examples and recipes |
| [99](chapters/99-exercises-challenges-and-answers.md) | Exercises, challenges, and answers |

## Prerequisites and installation

You will need Node.js, a package manager such as npm, and a React application. For a new project, use a current React starter or framework supported by your chosen deployment setup. Install Material UI and its default Emotion styling engine with:

```bash
npm install @mui/material @emotion/react @emotion/styled
```

Install the Material Icons package only if you need its icon components:

```bash
npm install @mui/icons-material
```

Optional packages such as Data Grid and date/time pickers are covered in their chapters. They are separate packages and may have their own peer dependencies or licensing options, so check their official setup guides before installing them.

## Version notes

Material UI and MUI X evolve over time. Examples should name the package and API they use, and learners should compare framework-specific setup with the documentation for their installed versions. The course focuses on the current `@mui/material` component library and introduces optional MUI X packages separately.

## Official references

- [Material UI documentation](https://mui.com/material-ui/)
- [Material UI installation](https://mui.com/material-ui/getting-started/installation/)
- [Material UI usage](https://mui.com/material-ui/getting-started/usage/)
- [Theming](https://mui.com/material-ui/customization/theming/)
- [MUI X Data Grid](https://mui.com/x/react-data-grid/)
- [Date and Time Pickers](https://mui.com/x/react-date-pickers/)

## License

This learning material is provided under the MIT License. See [LICENSE](LICENSE).

