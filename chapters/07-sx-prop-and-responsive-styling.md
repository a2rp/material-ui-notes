# 07 — The `sx` prop and responsive styling

The `sx` prop is a concise way to write theme-aware CSS on a Material UI component. It is useful for local layout and small customizations. Larger repeated styles often belong in a reusable component, theme, or stylesheet.

## Basic CSS with `sx`

```jsx
import Paper from '@mui/material/Paper';

<Paper sx={{ p: 2, borderRadius: 2, boxShadow: 3 }}>
  A padded surface
</Paper>
```

`sx` accepts CSS-like properties and MUI System shortcuts. `p` means padding. Many spacing values use the theme spacing scale. A number for `borderRadius` maps through the theme shape radius; `boxShadow` indexes the theme shadow scale. When unsure, inspect the rendered result.

## Theme tokens

Use theme values instead of hard-coded colors when the style should adapt to a theme.

```jsx
<Box
  sx={{
    color: 'primary.contrastText',
    bgcolor: 'primary.main',
    borderColor: 'divider',
    p: 2,
  }}
>
  Theme-aware message
</Box>
```

MUI resolves palette paths such as `primary.main` and `text.secondary`. This makes components more consistent and makes theme changes easier.

## Responsive values

An object can assign values at breakpoints:

```jsx
<Box sx={{ width: { xs: '100%', sm: 320, md: 420 }, p: { xs: 1, md: 3 } }}>
  Resizes with the screen
</Box>
```

For responsive CSS properties, MUI also supports breakpoint-keyed objects:

```jsx
<Box sx={{ display: { xs: 'block', md: 'flex' }, gap: { md: 2 } }}>
  Content
</Box>
```

Objects are easier to read when the breakpoint mapping matters. Avoid arrays unless you deliberately rely on breakpoint order; an object documents each breakpoint by name.

## Pseudo selectors and nested elements

Use `&` to refer to the current component in CSS selectors.

```jsx
<Button
  sx={{
    textTransform: 'none',
    '&:hover': { boxShadow: 4 },
    '&:focus-visible': { outline: '3px solid', outlineColor: 'primary.main' },
  }}
>
  Save
</Button>
```

Do not remove keyboard focus without providing a clear replacement. Prefer MUI's built-in focus behavior unless a design requires a tested custom treatment.

```jsx
<Card
  sx={{
    '& .description': { color: 'text.secondary' },
    '&:hover .description': { color: 'text.primary' },
  }}
>
  <Typography className="description">Details</Typography>
</Card>
```

For component-specific state, use documented state classes or props. Avoid selectors that depend on fragile generated class names.

## Theme callback

When a value depends on several theme tokens, use a callback:

```jsx
<Box
  sx={(theme) => ({
    p: theme.spacing(2),
    border: `1px solid ${theme.palette.divider}`,
    borderRadius: theme.shape.borderRadius,
    [theme.breakpoints.up('md')]: { p: theme.spacing(3) },
  })}
>
  Theme-aware panel
</Box>
```

The callback receives the active theme. For simple values, token paths are shorter.

## Compose `sx` styles

A component wrapper can accept an `sx` prop and combine it with base styles. The `sx` prop can be an object, callback, or array; when combining styles, follow the MUI API's supported pattern and preserve caller styles intentionally.

```jsx
function Panel({ children, sx = [] }) {
  return (
    <Paper sx={[
      { p: 2, border: 1, borderColor: 'divider' },
      ...(Array.isArray(sx) ? sx : [sx]),
    ]}>
      {children}
    </Paper>
  );
}
```

This example allows callers to add styles. If the wrapper must enforce a property, apply the enforced style after the caller styles.

## Do not turn `sx` into an everything API

Use `sx` for one-off styling or small variations. If several files repeat the same card style, create a `SummaryCard` component or a theme override. If a style is large, complex, or shared with non-MUI markup, a CSS module or dedicated stylesheet may be clearer.

## Exercises

1. Give a `Paper` padding, a divider border, and a rounded corner using theme tokens.
2. Make a block full-width on mobile and 400px wide at `md`.
3. Add a hover style without removing keyboard focus.
4. Explain when a repeated `sx` object should become a reusable component or theme rule.

### Answers

1. `<Paper sx={{ p: 2, border: 1, borderColor: 'divider', borderRadius: 2 }}>...</Paper>`.
2. `sx={{ width: { xs: '100%', md: 400 } }}`.
3. Add `&:hover` for pointer feedback and retain the component's focus indicator; if customizing `:focus-visible`, make the outline visible and high contrast.
4. When multiple components repeat the same design or behavior, centralize it to reduce drift and make changes in one place.

## Challenge: responsive callout

Build a callout with a heading and a button. On phones, stack them; on desktop, align them in a row. Use theme colors and preserve visible focus.

### One possible solution

```jsx
import Button from '@mui/material/Button';
import Paper from '@mui/material/Paper';
import Stack from '@mui/material/Stack';
import Typography from '@mui/material/Typography';

function Callout() {
  return (
    <Paper
      sx={{
        p: { xs: 2, md: 3 },
        bgcolor: 'primary.main',
        color: 'primary.contrastText',
      }}
    >
      <Stack direction={{ xs: 'column', md: 'row' }} spacing={2} alignItems="center">
        <Typography component="h2" variant="h6" sx={{ flexGrow: 1 }}>
          Ready to publish your first project?
        </Typography>
        <Button color="inherit" variant="outlined">Open guide</Button>
      </Stack>
    </Paper>
  );
}
```

## Key points

- `sx` is theme-aware CSS for local component styling.
- Use palette, spacing, and shape tokens for consistency.
- Responsive object values are explicit and mobile-first.
- Keep focus visible and avoid generated class selectors.
- Promote repeated styles into reusable components or theme rules.

## References

- [The `sx` prop](https://mui.com/system/getting-started/the-sx-prop/)
- [System properties](https://mui.com/system/properties/)
