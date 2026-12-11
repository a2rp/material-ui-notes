# 10 — Dark mode and CSS variable themes

A dark theme changes a coordinated set of colors such as text, surfaces, dividers, and action states. It is more than making the page background black. MUI supports a simple fixed dark palette and a richer multi-scheme setup.

## A fixed dark theme

For an app that should always be dark, use `palette.mode`:

```jsx
import CssBaseline from '@mui/material/CssBaseline';
import { createTheme, ThemeProvider } from '@mui/material/styles';

const theme = createTheme({
  palette: {
    mode: 'dark',
    primary: { main: '#90caf9' },
  },
});

function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <Dashboard />
    </ThemeProvider>
  );
}
```

`CssBaseline` also applies the theme background to the document body. If you define custom surface colors, test cards, menus, dialogs, and disabled states too.

## Light and dark color schemes

For an app with both schemes, use `colorSchemes` in the current theme API:

```jsx
import { createTheme, ThemeProvider } from '@mui/material/styles';

const theme = createTheme({
  colorSchemes: {
    light: true,
    dark: true,
  },
});

function App() {
  return <ThemeProvider theme={theme}><Dashboard /></ThemeProvider>;
}
```

This enables light and dark palettes and supports system preference. You can add scheme-specific palette tokens in `colorSchemes.light.palette` and `colorSchemes.dark.palette`. If you also define `palette`, note that it can take precedence over values from `colorSchemes`; consult the current documentation before mixing the APIs.

## Add a mode toggle

`useColorScheme` reads and changes the mode. Its mode can be `undefined` on the first render while the initial preference is resolved, so guard the control.

```jsx
import Button from '@mui/material/Button';
import { useColorScheme } from '@mui/material/styles';

function ModeButton() {
  const { mode, setMode } = useColorScheme();

  if (!mode) return null;

  const nextMode = mode === 'dark' ? 'light' : 'dark';
  return (
    <Button onClick={() => setMode(nextMode)}>
      Switch to {nextMode} mode
    </Button>
  );
}
```

Add `ModeButton` under the same `ThemeProvider`. In a real app, consider a three-way option for Light, Dark, and System rather than a simple toggle.

## Avoid mode-specific styling flicker

When building a multi-scheme theme, prefer scheme-aware tokens and `theme.applyStyles('dark', styles)` instead of checking `theme.palette.mode` inside every style callback. CSS variables can generate scheme values and help avoid a flash of the wrong theme, including during server rendering.

```jsx
<Box
  sx={[
    { bgcolor: 'background.paper', color: 'text.primary' },
    (theme) => theme.applyStyles('dark', {
      borderColor: theme.vars.palette.divider,
    }),
  ]}
>
  Scheme-aware surface
</Box>
```

To enable CSS variables explicitly, use `createTheme({ cssVariables: true, colorSchemes: { dark: true } })` according to the current docs. For a manual toggle with SSR, configure the initialization script and provider consistently to prevent a light-to-dark flash.

## Respect system preference

The default mode can follow the operating system preference. If your product stores a user's choice, provide a predictable way to change and persist it. Do not assume every visitor wants dark mode. Use sufficient contrast and test focus indicators, charts, and images in both schemes.

## Exercises

1. Make a fixed dark app theme and include `CssBaseline`.
2. Add light and dark schemes and a button that switches between them.
3. Why should a mode toggle handle `mode === undefined`?
4. List three UI surfaces that should be checked after adding dark mode.

### Answers

1. Create a theme with `palette: { mode: 'dark' }` and wrap the app in `ThemeProvider` plus `CssBaseline`.
2. Configure `colorSchemes: { light: true, dark: true }`, call `useColorScheme`, and use `setMode('light')` or `setMode('dark')`.
3. The initial mode may not be known on the first render. Reading or toggling it as though it were settled can show the wrong label or cause hydration problems.
4. Cards/surfaces, menus/dialogs, focus rings, disabled controls, charts, and form fields are good examples.

## Challenge: accessible theme selector

Create a simple selector for Light, Dark, and System. Keep the current selection visible and call `setMode` with the selected value. Ensure it does not try to set a value before mode initialization.

### One possible solution

```jsx
import FormControl from '@mui/material/FormControl';
import InputLabel from '@mui/material/InputLabel';
import MenuItem from '@mui/material/MenuItem';
import Select from '@mui/material/Select';
import { useColorScheme } from '@mui/material/styles';

function ColorModeSelect() {
  const { mode, setMode } = useColorScheme();
  if (!mode) return null;

  return (
    <FormControl size="small" sx={{ minWidth: 140 }}>
      <InputLabel id="color-mode-label">Color mode</InputLabel>
      <Select
        labelId="color-mode-label"
        label="Color mode"
        value={mode}
        onChange={(event) => setMode(event.target.value)}
      >
        <MenuItem value="light">Light</MenuItem>
        <MenuItem value="dark">Dark</MenuItem>
        <MenuItem value="system">System</MenuItem>
      </Select>
    </FormControl>
  );
}
```

Check the exact `useColorScheme` behavior for the version installed in your app and test the selector with both system preferences.

## Key points

- Use `palette.mode` for a fixed dark theme and `colorSchemes` for multiple schemes.
- A mode toggle should guard the unresolved initial mode.
- Prefer scheme-aware CSS variables and `theme.applyStyles` for custom dark styles.
- Test contrast, focus, and all surfaces in both modes.

## References

- [Dark mode](https://mui.com/material-ui/customization/dark-mode/)
- [CSS theme variables](https://mui.com/material-ui/customization/css-theme-variables/usage/)
