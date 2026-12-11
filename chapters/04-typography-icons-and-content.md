# 04 — Typography, icons, and content

Text and icons carry meaning. MUI helps make them visually consistent, but your choices still need to be readable and accessible.

## Typography: visual style and HTML meaning

`Typography` connects a theme variant (visual treatment) to a semantic HTML element. Choose both on purpose. A page title should usually be an `h1`; the `variant` controls how it looks.

```jsx
import Typography from '@mui/material/Typography';

function ArticleIntro() {
  return (
    <header>
      <Typography variant="h3" component="h1" gutterBottom>
        Learn Material UI
      </Typography>
      <Typography variant="subtitle1" color="text.secondary">
        Build interfaces one small component at a time.
      </Typography>
    </header>
  );
}
```

A common mistake is using `h1` repeatedly just because you want large text. Keep heading levels in a meaningful order, then choose a visual `variant` independently. Other variants include `body1`, `body2`, `caption`, `overline`, and `button`.

## Body text and line length

```jsx
<Typography variant="body1" sx={{ maxWidth: 68 }}>
  Short paragraphs are easier to read than a very wide line that stretches
  across the whole screen.
</Typography>
```

`maxWidth` is interpreted as CSS length in this context (`68px` here is likely too small), so a practical text measure can use a relative unit or theme spacing deliberately. For example:

```jsx
<Typography variant="body1" sx={{ maxWidth: '65ch', lineHeight: 1.7 }}>
  A line length near sixty-five characters is a useful starting point for
  comfortable reading. Check the result at the actual font and viewport size.
</Typography>
```

## Color should not be the only signal

Theme text colors adapt to light and dark palettes:

```jsx
<Typography color="text.primary">Main content</Typography>
<Typography color="text.secondary">Supporting detail</Typography>
<Typography color="error.main">Payment failed</Typography>
```

If a status matters, communicate it with text or an icon as well as color. “Failed” is clearer than a red dot alone.

## Icons

Install the icon package separately. Import only icons you use and give icon-only controls an accessible name.

```bash
npm install @mui/icons-material
```

```jsx
import DeleteIcon from '@mui/icons-material/Delete';
import IconButton from '@mui/material/IconButton';

function RemoveButton({ onRemove }) {
  return (
    <IconButton aria-label="Delete item" onClick={onRemove} color="error">
      <DeleteIcon />
    </IconButton>
  );
}
```

For a decorative icon next to visible text, hide the icon from assistive technology so the label is not repeated:

```jsx
import SaveIcon from '@mui/icons-material/Save';
import Button from '@mui/material/Button';

<Button startIcon={<SaveIcon aria-hidden="true" />}>Save changes</Button>
```

Use `startIcon` and `endIcon` where available; they handle spacing consistently. Avoid using an icon glyph as the only clue for an unfamiliar action.

## Links and button actions

Use a link for navigation and a button for an action. MUI `Link` can style a real anchor:

```jsx
import Link from '@mui/material/Link';

<Link href="/guides/forms">Read the forms guide</Link>
```

A button may render as an anchor when it navigates:

```jsx
import Button from '@mui/material/Button';

<Button component="a" href="/courses" variant="outlined">
  Browse courses
</Button>
```

In an app using a router, use that router's documented link integration. Do not put an interactive button inside another link.

## Rich content with lists

Use semantic lists for multiple related facts:

```jsx
import List from '@mui/material/List';
import ListItem from '@mui/material/ListItem';
import ListItemText from '@mui/material/ListItemText';

<List aria-label="Course benefits">
  <ListItem><ListItemText primary="Short lessons" /></ListItem>
  <ListItem><ListItemText primary="Runnable examples" /></ListItem>
  <ListItem><ListItemText primary="Practice with answers" /></ListItem>
</List>
```

The accessible label helps identify the list when its purpose is not obvious from nearby text. Do not add ARIA labels unnecessarily when a visible heading already provides a clear name.

## Exercises

1. Make a page title that looks like `h4` but uses semantic `h1` markup.
2. Add a delete `IconButton` with a meaningful accessible name.
3. Write one external link and one action button. Decide which is navigation and which changes data.
4. Create a success message that does not rely on green color alone.

### Answers

1. `<Typography variant="h4" component="h1">Settings</Typography>`.
2. Import `DeleteIcon` and render `<IconButton aria-label="Delete project"><DeleteIcon /></IconButton>`.
3. A guide link can use `Link href="/guide"`; a save action uses `Button onClick={save}>Save</Button>`.
4. Use `<Alert severity="success">Profile saved successfully.</Alert>`; both the icon/color and readable text convey success.

## Challenge: accessible article header

Build an article header with an `h1`, a muted subtitle, an author line, and a “Share article” icon button. The title and subtitle should wrap on a narrow screen. Add a visible label for the icon-only button through `aria-label`.

### One possible solution

```jsx
import ShareIcon from '@mui/icons-material/Share';
import IconButton from '@mui/material/IconButton';
import Stack from '@mui/material/Stack';
import Typography from '@mui/material/Typography';

function ArticleHeader({ onShare }) {
  return (
    <Stack direction="row" spacing={2} alignItems="flex-start">
      <Stack spacing={0.5} sx={{ minWidth: 0, flexGrow: 1 }}>
        <Typography variant="h4" component="h1">Accessible UI Basics</Typography>
        <Typography color="text.secondary">
          A practical introduction to clear component design.
        </Typography>
        <Typography variant="body2">Written by Alex Morgan</Typography>
      </Stack>
      <IconButton aria-label="Share article" onClick={onShare}>
        <ShareIcon />
      </IconButton>
    </Stack>
  );
}
```

## Key points

- `variant` controls appearance; `component` controls semantic HTML.
- Use heading levels to describe document structure.
- Give icon-only controls an accessible name.
- Use links for navigation and buttons for actions.
- Pair color with text or another recognizable status cue.

## References

- [Typography](https://mui.com/material-ui/react-typography/)
- [Icons](https://mui.com/material-ui/icons/)
- [Link](https://mui.com/material-ui/react-link/)
