# 01 — Prerequisites and installation

## What Material UI does

Material UI (often shortened to MUI) is a React component library. It gives you ready-to-use interface parts such as buttons, text fields, cards, menus, and dialogs. You still write React code to decide what appears and how it behaves; MUI supplies the component and its default styling.

Think of building a page like furnishing a room. React is the plan and the actions in the room. MUI provides well-made furniture that you can arrange and customize.

## Before you start

You should be comfortable with these basics:

- HTML elements such as headings, buttons, labels, and forms.
- CSS properties such as color, spacing, and width.
- JavaScript variables, functions, arrays, and imports.
- React components and JSX. A component is a function that returns UI.

You do not need to memorize every React feature first. This course explains the React ideas needed for each example.

## Create a small React project

Use a current React starter. For example, Vite can create a simple React app:

```bash
npm create vite@latest mui-playground -- --template react
cd mui-playground
npm install
npm run dev
```

Open the local URL printed by the development server. You should see the starter page. Keep that terminal running while you work; stop the server with `Ctrl+C`.

If you already have a React project, use its folder and skip project creation. Do not create a second app inside the first one.

## Install Material UI

Material UI's default styling engine is Emotion. Install the component library and both Emotion packages:

```bash
npm install @mui/material @emotion/react @emotion/styled
```

The React and React DOM packages are peer dependencies, so the React app must already have them installed. Add icons only if you need them:

```bash
npm install @mui/icons-material
```

Keep optional packages optional. For example, Data Grid and date pickers are separate MUI X packages and are introduced later.

## Your first component

Replace the starter component with a small MUI button. In `src/App.jsx`:

```jsx
import Button from '@mui/material/Button';

export default function App() {
  return (
    <main>
      <h1>My first Material UI page</h1>
      <Button variant="contained">Say hello</Button>
    </main>
  );
}
```

`Button` is imported from the package. JSX places it in the page. The `variant` prop selects a visual style, and the text between the tags is its child content. The browser should update automatically when you save.

Try two other variants:

```jsx
<Button variant="outlined">Save draft</Button>
<Button variant="text">Cancel</Button>
```

Use one import near the top of the file, then render as many buttons as needed. A component import does not create a button until you use it in JSX.

## Add the recommended global setup

Add the responsive viewport tag to the `<head>` of `index.html`:

```html
<meta name="viewport" content="initial-scale=1, width=device-width" />
```

This lets mobile browsers size the page to the device width. MUI also provides `CssBaseline`, a small global reset. Add it near the top-level page in `src/App.jsx`:

```jsx
import CssBaseline from '@mui/material/CssBaseline';
import Button from '@mui/material/Button';

export default function App() {
  return (
    <>
      <CssBaseline />
      <main>
        <h1>My first Material UI page</h1>
        <Button variant="contained">Say hello</Button>
      </main>
    </>
  );
}
```

The fragment (`<>...</>`) groups sibling elements without adding an extra DOM element. `CssBaseline` is optional, but it provides consistent browser defaults and works well with MUI themes.

## A second example: a welcome card

```jsx
import Button from '@mui/material/Button';
import Card from '@mui/material/Card';
import CardContent from '@mui/material/CardContent';
import Typography from '@mui/material/Typography';

export default function WelcomeCard() {
  return (
    <Card>
      <CardContent>
        <Typography variant="h5" component="h2" gutterBottom>
          Welcome, learner!
        </Typography>
        <Typography color="text.secondary">
          Your React app can now use Material UI components.
        </Typography>
        <Button sx={{ mt: 2 }} variant="contained">
          Start learning
        </Button>
      </CardContent>
    </Card>
  );
}
```

`Typography` gives text a consistent theme style. `component="h2"` chooses semantic HTML while `variant="h5"` chooses visual sizing. `sx` is MUI's convenient styling prop; `mt: 2` means theme-based top margin. We will study it later.

## Common setup problems

- **Cannot find module `@mui/material/...`:** Run the install command from the folder containing the app's `package.json`.
- **The page is still the Vite starter:** Confirm you edited the file imported by `src/main.jsx`, usually `src/App.jsx`.
- **The dev server stopped:** Run `npm run dev` again.
- **An icon import fails:** Install `@mui/icons-material`, or remove the icon import if you do not need it.
- **A package conflict appears:** Read the complete npm message and check your React and MUI versions. Do not randomly delete `package-lock.json`; first understand which packages require incompatible versions.

## Exercises

1. Install MUI in a React app and render one contained button.
2. Add an outlined button and a text button below it. Give each a different label.
3. Build a card with a heading, one sentence, and a button.
4. Explain in your own words what React does and what Material UI supplies.

### Answers

1. Install `@mui/material @emotion/react @emotion/styled`, import `Button`, and render `<Button variant="contained">Continue</Button>`.
2. Render `<Button variant="outlined">Save</Button>` and `<Button variant="text">Cancel</Button>` after the first button.
3. Compose `Card`, `CardContent`, `Typography`, and `Button` as in the welcome-card example.
4. React describes and updates the interface. Material UI supplies reusable React components and a design system for styling them.

## Challenge: make a tiny welcome page

Create a page with a page title, a short paragraph, a card, and two actions: “Create account” and “Learn more”. Add `CssBaseline`. Use a contained variant for the main action and an outlined variant for the secondary action.

### One possible solution

```jsx
import Button from '@mui/material/Button';
import Card from '@mui/material/Card';
import CardContent from '@mui/material/CardContent';
import CssBaseline from '@mui/material/CssBaseline';
import Stack from '@mui/material/Stack';
import Typography from '@mui/material/Typography';

export default function App() {
  return (
    <>
      <CssBaseline />
      <Stack spacing={2} sx={{ maxWidth: 480, mx: 'auto', p: 3 }}>
        <Typography variant="h4" component="h1">Welcome</Typography>
        <Typography>Practice building a clear interface with reusable components.</Typography>
        <Card>
          <CardContent>
            <Typography variant="h6" component="h2">Ready to begin?</Typography>
            <Typography color="text.secondary" sx={{ mb: 2 }}>
              Create an account or explore the learning path first.
            </Typography>
            <Stack direction="row" spacing={1}>
              <Button variant="contained">Create account</Button>
              <Button variant="outlined">Learn more</Button>
            </Stack>
          </CardContent>
        </Card>
      </Stack>
    </>
  );
}
```

## Key points

- MUI components are React components; import and render them with JSX.
- Install `@mui/material` together with the default Emotion packages.
- Use the viewport meta tag for a mobile-friendly viewport.
- `CssBaseline` is optional but useful for a consistent starting point.
- Start with a small example, then compose components into a page.

## References

- [Material UI installation](https://mui.com/material-ui/getting-started/installation/)
- [Material UI usage](https://mui.com/material-ui/getting-started/usage/)
- [CssBaseline](https://mui.com/material-ui/react-css-baseline/)
