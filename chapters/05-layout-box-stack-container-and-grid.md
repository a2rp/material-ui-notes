# 05 — Layout with Box, Stack, Container, and Grid

MUI offers layout components that make common CSS patterns quick to express. Choose the component that matches the layout problem; do not use every component just because it exists.

## Box: a flexible building block

`Box` renders a `div` by default and accepts the `sx` prop. Use it for a small wrapper or when you need CSS-system properties.

```jsx
import Box from '@mui/material/Box';

<Box sx={{ p: 2, border: 1, borderColor: 'divider', borderRadius: 2 }}>
  A padded box
</Box>
```

The spacing shorthand maps to the theme spacing scale: `p` is padding, `px` is horizontal padding, `mt` is top margin. With the default scale, `p: 2` normally maps to 16 CSS pixels, but a customized theme can change that scale.

Choose semantic HTML when it matters:

```jsx
<Box component="main" sx={{ p: { xs: 2, md: 4 } }}>
  Main page content
</Box>
```

## Stack: one direction with consistent gaps

Use `Stack` for a row or column of items. It is often clearer than adding margins to every child.

```jsx
import Button from '@mui/material/Button';
import Stack from '@mui/material/Stack';

<Stack direction="row" spacing={2}>
  <Button variant="contained">Save</Button>
  <Button>Cancel</Button>
</Stack>
```

A responsive stack can change direction at a breakpoint:

```jsx
<Stack direction={{ xs: 'column', sm: 'row' }} spacing={2}>
  <Button fullWidth>Continue</Button>
  <Button fullWidth variant="outlined">Back</Button>
</Stack>
```

If `fullWidth` buttons sit in a row on desktop, each still expands to its available width. Adjust that behavior when it does not fit your design.

## Container: readable page width

Use `Container` to center content and limit its maximum width.

```jsx
import Container from '@mui/material/Container';

<Container maxWidth="md">
  <h1>Course details</h1>
  <p>The content stays within a readable page width.</p>
</Container>
```

The `maxWidth` options follow theme breakpoints (`sm`, `md`, `lg`, and so on). Use `disableGutters` only when you intentionally want to remove the horizontal padding.

## Grid: responsive rows and columns

The current MUI Grid uses `container` and responsive `size` values. It is based on flexbox and is designed for a responsive layout with gaps.

```jsx
import Grid from '@mui/material/Grid';
import Paper from '@mui/material/Paper';

function Item({ children }) {
  return <Paper sx={{ p: 2 }}>{children}</Paper>;
}

function DashboardTiles() {
  return (
    <Grid container spacing={2}>
      <Grid size={{ xs: 12, sm: 6, md: 4 }}><Item>Users</Item></Grid>
      <Grid size={{ xs: 12, sm: 6, md: 4 }}><Item>Orders</Item></Grid>
      <Grid size={{ xs: 12, sm: 12, md: 4 }}><Item>Revenue</Item></Grid>
    </Grid>
  );
}
```

A `size` value is relative to the column count at that breakpoint (12 by default). `xs: 12` means full width on extra-small screens; `sm: 6` means half-width from the small breakpoint onward. The `spacing` prop adds gaps. Grid is useful for rows and columns; for a complex two-dimensional layout, CSS Grid with `Box` may be a better fit.

### Custom column count

```jsx
<Grid container columns={{ xs: 4, md: 12 }} spacing={2}>
  <Grid size={{ xs: 2, md: 3 }}>A</Grid>
  <Grid size={{ xs: 2, md: 9 }}>B</Grid>
</Grid>
```

Here the first item occupies half the four-column mobile grid and one quarter of the twelve-column desktop grid.

## Put layout pieces together

```jsx
import Container from '@mui/material/Container';
import Grid from '@mui/material/Grid';
import Paper from '@mui/material/Paper';
import Stack from '@mui/material/Stack';
import Typography from '@mui/material/Typography';

function Overview() {
  return (
    <Container maxWidth="lg">
      <Stack spacing={3} sx={{ py: 4 }}>
        <Typography variant="h4" component="h1">Overview</Typography>
        <Grid container spacing={2}>
          {['Visitors', 'Signups', 'Tasks'].map((label) => (
            <Grid key={label} size={{ xs: 12, sm: 4 }}>
              <Paper sx={{ p: 2 }}>
                <Typography color="text.secondary">{label}</Typography>
                <Typography variant="h5">128</Typography>
              </Paper>
            </Grid>
          ))}
        </Grid>
      </Stack>
    </Container>
  );
}
```

The page has one centered width, a vertical stack for sections, and a grid for tiles. Each component has a clear job.

## Common layout mistakes

- Using `Grid` for a simple vertical list: `Stack` may be simpler.
- Adding margin to every child instead of using `spacing`.
- Forgetting responsive sizes, causing a narrow layout to overflow.
- Assuming `spacing={2}` always means 2px; it is theme spacing.
- Copying Grid examples from an older major version. Current examples use `size`; follow your installed version's docs.

## Exercises

1. Center a content page and cap its width with `Container`.
2. Put a title and two buttons in a vertical `Stack` with consistent gaps.
3. Make four cards that are full-width on phones, half-width on small screens, and one quarter-width on desktop.
4. Explain when `Stack` is easier than `Grid`.

### Answers

1. Wrap the content in `<Container maxWidth="md">...</Container>`.
2. Use `<Stack spacing={2}>` with the title and both buttons as children.
3. Map four cards into `<Grid container spacing={2}>`, with each child `<Grid size={{ xs: 12, sm: 6, md: 3 }}>`.
4. Stack is for a straightforward one-direction sequence; Grid is for rows and columns whose widths vary across breakpoints.

## Challenge: responsive profile layout

Build a page with a profile summary and a details panel. On phones they should stack. From medium screens onward the summary should use one third of the row and details two thirds. Center the page and add spacing.

### One possible solution

```jsx
import Container from '@mui/material/Container';
import Grid from '@mui/material/Grid';
import Paper from '@mui/material/Paper';
import Stack from '@mui/material/Stack';
import Typography from '@mui/material/Typography';

export default function ProfilePage() {
  return (
    <Container maxWidth="lg">
      <Stack spacing={3} sx={{ py: 4 }}>
        <Typography variant="h4" component="h1">Profile</Typography>
        <Grid container spacing={2}>
          <Grid size={{ xs: 12, md: 4 }}>
            <Paper sx={{ p: 3 }}>
              <Typography variant="h6" component="h2">Taylor Kim</Typography>
              <Typography color="text.secondary">Product designer</Typography>
            </Paper>
          </Grid>
          <Grid size={{ xs: 12, md: 8 }}>
            <Paper sx={{ p: 3 }}>
              <Typography variant="h6" component="h2">About</Typography>
              <Typography>Designs accessible tools for growing teams.</Typography>
            </Paper>
          </Grid>
        </Grid>
      </Stack>
    </Container>
  );
}
```

## Key points

- Use `Box` for flexible wrappers, `Stack` for one-direction flow, `Container` for page width, and `Grid` for responsive columns.
- MUI spacing comes from the theme scale.
- Current Grid examples use responsive `size` values.
- Use semantic `component` values for page regions when appropriate.

## References

- [Box](https://mui.com/material-ui/react-box/)
- [Stack](https://mui.com/material-ui/react-stack/)
- [Container](https://mui.com/material-ui/react-container/)
- [Grid](https://mui.com/material-ui/react-grid/)
