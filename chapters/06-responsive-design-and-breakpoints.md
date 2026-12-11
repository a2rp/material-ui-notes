# 06 — Responsive design and breakpoints

Responsive design means the interface adapts to available space and input, not simply that it shrinks. Start with a narrow screen, keep content readable, and add columns only when they fit.

## MUI breakpoints

MUI themes provide named breakpoints: `xs`, `sm`, `md`, `lg`, and `xl`. The defaults are mobile-first thresholds, but a customized theme can change them. Use the names in responsive `sx` values and component props.

```jsx
import Box from '@mui/material/Box';
import Typography from '@mui/material/Typography';

<Box sx={{ p: { xs: 2, md: 4 } }}>
  <Typography variant="h3" component="h1" sx={{ fontSize: { xs: '1.5rem', md: '3rem' } }}>
    Responsive heading
  </Typography>
</Box>
```

At `xs`, padding is smaller and the heading is compact. At `md` and wider, they grow. Breakpoint values are mobile-first: a value at a larger breakpoint applies at that width and above until another value overrides it.

## Responsive layout with Grid

```jsx
import Grid from '@mui/material/Grid';
import Paper from '@mui/material/Paper';

const reports = ['Visits', 'Revenue', 'Orders', 'Returns'];

function ReportCards() {
  return (
    <Grid container spacing={{ xs: 1, sm: 2, lg: 3 }}>
      {reports.map((report) => (
        <Grid key={report} size={{ xs: 12, sm: 6, lg: 3 }}>
          <Paper sx={{ p: 2, minHeight: 120 }}>{report}</Paper>
        </Grid>
      ))}
    </Grid>
  );
}
```

The cards stack on phones, form two columns on small screens, and four columns at large widths. Use content-driven breakpoints: if a navigation label wraps awkwardly at 850px, the breakpoint may need adjustment rather than blindly following a device label.

## Responsive Stack

```jsx
import Stack from '@mui/material/Stack';

<Stack
  direction={{ xs: 'column', sm: 'row' }}
  spacing={{ xs: 1, sm: 2 }}
  alignItems={{ xs: 'stretch', sm: 'center' }}
>
  <SearchField />
  <FilterButton />
</Stack>
```

Check that children still make sense in both directions. A wide search field can use `flexGrow: 1` to take the available row space.

## Use CSS responsiveness for visual differences

Prefer responsive CSS through `sx` when only appearance or layout changes. It can be evaluated by CSS without choosing a different React tree.

```jsx
<Box
  sx={{
    display: 'grid',
    gridTemplateColumns: { xs: '1fr', md: '240px 1fr' },
    gap: 2,
  }}
>
  <Navigation />
  <Article />
</Box>
```

A CSS grid is useful for a two-dimensional page shell. The MUI `Grid` component is convenient for rows and columns of responsive items.

## Use `useMediaQuery` only when behavior changes

Sometimes the component behavior must change, for example a permanent sidebar becomes a temporary drawer. For that, use `useMediaQuery` with the theme breakpoint.

```jsx
import * as React from 'react';
import useMediaQuery from '@mui/material/useMediaQuery';
import { useTheme } from '@mui/material/styles';

function NavigationMode() {
  const theme = useTheme();
  const isWide = useMediaQuery(theme.breakpoints.up('md'));
  return isWide ? <DesktopNavigation /> : <MobileNavigation />;
}
```

This introduces a server-rendering consideration: the server may not know the browser viewport, so the first server and client renders can differ. Prefer CSS for visual changes; if the query is needed in SSR, read the MUI `useMediaQuery` SSR guidance and configure its initial match behavior appropriately.

## Test actual widths and text

Check more than one device preset. Also resize continuously and try long labels, translated text, browser zoom, and keyboard navigation. Watch for horizontal scrolling, clipped dialogs, tiny tap targets, and controls that wrap into confusing order.

## Exercises

1. Make a card grid that has one column below `sm`, two columns at `sm`, and three at `lg`.
2. Change a search-and-filter row into a vertical stack on phones.
3. Explain why CSS breakpoints are usually better than `useMediaQuery` for visual changes.
4. Name three content checks besides viewport width.

### Answers

1. Use `size={{ xs: 12, sm: 6, lg: 4 }}` with `Grid container spacing={2}`.
2. Use `Stack direction={{ xs: 'column', sm: 'row' }}` and test whether the field and button widths suit each mode.
3. CSS changes layout without changing the React tree, avoiding extra rendering logic and reducing server/client mismatch risks.
4. Test long text, translated text, zoom, keyboard focus, and narrow dialogs; any three are valid.

## Challenge: responsive dashboard header

Create a header with a title, search field, and “Add report” button. On narrow screens place each item on its own row. At `md` and above place them in one aligned row; let the search field grow.

### One possible solution

```jsx
import Button from '@mui/material/Button';
import Stack from '@mui/material/Stack';
import TextField from '@mui/material/TextField';
import Typography from '@mui/material/Typography';

function DashboardHeader() {
  return (
    <Stack
      direction={{ xs: 'column', md: 'row' }}
      spacing={2}
      alignItems={{ xs: 'stretch', md: 'center' }}
    >
      <Typography variant="h4" component="h1">Reports</Typography>
      <TextField label="Search reports" size="small" sx={{ flexGrow: 1 }} />
      <Button variant="contained">Add report</Button>
    </Stack>
  );
}
```

## Key points

- Design from small screens upward; breakpoints are thresholds, not device labels.
- Use responsive `sx` and component props for layout changes.
- Reserve `useMediaQuery` for behavior that truly changes.
- Test text, zoom, interaction, and intermediate widths.

## References

- [Breakpoints](https://mui.com/material-ui/customization/breakpoints/)
- [Responsive values in the `sx` prop](https://mui.com/system/getting-started/usage/#responsive-values)
- [useMediaQuery](https://mui.com/material-ui/react-use-media-query/)

