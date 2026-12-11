# 09 — Theme, palette, typography, and design tokens

A theme is the shared design configuration for your app. Instead of repeating the same color, spacing, or corner shape in many components, define a value once and use it consistently.

## Create and provide a theme

`createTheme` builds a theme object. `ThemeProvider` makes it available to MUI components below it in the React tree.

```jsx
import CssBaseline from '@mui/material/CssBaseline';
import { createTheme, ThemeProvider } from '@mui/material/styles';

const theme = createTheme({
  palette: {
    primary: { main: '#2457c5' },
    secondary: { main: '#8a3ffc' },
  },
  shape: { borderRadius: 10 },
});

export default function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <YourPages />
    </ThemeProvider>
  );
}
```

Usually create the theme outside the component so it is not recreated on every render. Use one provider near the application root unless you intentionally need a nested theme.

## Palette roles

Use palette roles based on purpose, not just a literal color name.

```jsx
<Button color="primary" variant="contained">Continue</Button>
<Alert severity="warning">Review this information.</Alert>
<Typography color="text.secondary">Optional details</Typography>
<Box sx={{ bgcolor: 'background.paper', border: 1, borderColor: 'divider' }} />
```

The `main`, `light`, `dark`, and `contrastText` tokens describe a color family. You can customize `main`; MUI can derive some related shades. If you define `contrastText` manually, check that text has sufficient contrast against the background.

## Typography tokens

Customize the typeface and variants centrally:

```jsx
const theme = createTheme({
  typography: {
    fontFamily: 'Arial, sans-serif',
    h1: { fontWeight: 700, letterSpacing: '-0.03em' },
    button: { textTransform: 'none', fontWeight: 600 },
  },
});
```

Use semantic heading levels in JSX even when the visual variant differs. A design token is not a substitute for a clear document outline.

## Spacing and shape

MUI's spacing helper and System shorthand use the theme spacing scale. With the default base, `theme.spacing(2)` returns `16px`; a customized scale changes that result.

```jsx
import { useTheme } from '@mui/material/styles';

function SpacingExample() {
  const theme = useTheme();
  return <div style={{ padding: theme.spacing(2) }}>Two spacing units</div>;
}
```

Most components use the theme shape radius for rounded corners. Change `shape.borderRadius` if your product uses a different radius system.

## Read the theme in custom code

```jsx
import { useTheme } from '@mui/material/styles';
import Box from '@mui/material/Box';

function ThemePanel() {
  const theme = useTheme();
  return (
    <Box sx={{ p: 2, border: 1, borderColor: 'divider' }}>
      <strong>{theme.palette.primary.main}</strong>
    </Box>
  );
}
```

Prefer a token path in `sx` for ordinary styling. `useTheme` is helpful when custom logic or a non-MUI integration must inspect theme values.

## Add custom palette colors

MUI recognizes built-in palette roles such as `primary`, `secondary`, `error`, `warning`, `info`, and `success`. For an additional color, use the supported `augmentColor` pattern or define typed theme augmentation when using TypeScript. Keep the semantic name useful, such as `brand` or `neutral`, and document it. In TypeScript, augment the Palette and PaletteOptions interfaces so both theme creation and component props stay correctly typed.

## Avoid over-customization

A theme is most useful for values that truly repeat. Do not create a theme token for every one-off pixel value. Start with brand colors, typography, shape, spacing, and component defaults that are shared across screens. Keep local exceptions local.

## Exercises

1. Create a theme with a custom primary color and 12px rounded corners.
2. Change button typography so button labels keep their capitalization.
3. Use a theme palette token for secondary text rather than hard-coding gray.
4. Explain why `createTheme` usually belongs outside the page component.

### Answers

1. `createTheme({ palette: { primary: { main: '#2457c5' } }, shape: { borderRadius: 12 } })`.
2. Add `typography: { button: { textTransform: 'none' } }`.
3. Use `color="text.secondary"` or `sx={{ color: 'text.secondary' }}`.
4. The theme is static configuration; defining it at module scope avoids rebuilding it on every render and makes one shared design system easy to inspect.

## Challenge: small brand theme

Create a root theme with a blue primary color, a purple secondary color, a custom font stack, and `CssBaseline`. Render a contained primary button and a secondary text label.

### One possible solution

```jsx
import Button from '@mui/material/Button';
import CssBaseline from '@mui/material/CssBaseline';
import Typography from '@mui/material/Typography';
import { createTheme, ThemeProvider } from '@mui/material/styles';

const theme = createTheme({
  palette: {
    primary: { main: '#2457c5' },
    secondary: { main: '#8a3ffc' },
  },
  typography: { fontFamily: 'Inter, Arial, sans-serif' },
});

export default function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <Typography color="text.secondary">Welcome back</Typography>
      <Button variant="contained" color="primary">Continue</Button>
    </ThemeProvider>
  );
}
```

## Key points

- A theme centralizes shared design decisions.
- `ThemeProvider` supplies the theme to descendant components.
- Prefer semantic palette roles and theme tokens to repeated literal values.
- Use semantic HTML separately from typography's visual variants.
- Keep the theme focused on shared values.

## References

- [Theming](https://mui.com/material-ui/customization/theming/)
- [Palette](https://mui.com/material-ui/customization/palette/)
- [Typography customization](https://mui.com/material-ui/customization/typography/)
