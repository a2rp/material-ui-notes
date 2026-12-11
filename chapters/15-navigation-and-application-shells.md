# 15 — Navigation and application shells

An application shell is the persistent frame around pages: a header, navigation, main content, and sometimes a footer. A clear shell helps users understand where they are and how to move around.

## App bar and toolbar

```jsx
import AppBar from '@mui/material/AppBar';
import Box from '@mui/material/Box';
import Button from '@mui/material/Button';
import Toolbar from '@mui/material/Toolbar';
import Typography from '@mui/material/Typography';

function Header() {
  return (
    <AppBar position="static">
      <Toolbar>
        <Typography variant="h6" component="div" sx={{ flexGrow: 1 }}>
          Acme Portal
        </Typography>
        <Button color="inherit">Profile</Button>
      </Toolbar>
    </AppBar>
  );
}
```

`position="static"` stays in the normal flow. A fixed or sticky app bar can cover content; account for its height and test keyboard navigation if you choose one.

## Navigation list

Use real links for destinations. In a router-based app, connect each item using the router's documented link component.

```jsx
import List from '@mui/material/List';
import ListItemButton from '@mui/material/ListItemButton';
import ListItemText from '@mui/material/ListItemText';

const links = [
  { href: '/overview', label: 'Overview' },
  { href: '/reports', label: 'Reports' },
  { href: '/settings', label: 'Settings' },
];

function PrimaryNavigation({ currentPath }) {
  return (
    <List component="nav" aria-label="Primary navigation">
      {links.map((link) => (
        <ListItemButton
          key={link.href}
          component="a"
          href={link.href}
          selected={currentPath === link.href}
        >
          <ListItemText primary={link.label} />
        </ListItemButton>
      ))}
    </List>
  );
}
```

`selected` communicates the current page visually. In a real router, derive `currentPath` from its location API and consider `aria-current="page"` on the active link.

## Permanent desktop drawer, temporary mobile drawer

A temporary drawer behaves like a modal navigation panel on small screens. A permanent drawer remains visible on larger screens. This example uses a media query for the behavior change.

```jsx
import * as React from 'react';
import Button from '@mui/material/Button';
import Drawer from '@mui/material/Drawer';
import useMediaQuery from '@mui/material/useMediaQuery';
import { useTheme } from '@mui/material/styles';

function ResponsiveNavigation() {
  const theme = useTheme();
  const desktop = useMediaQuery(theme.breakpoints.up('md'));
  const [open, setOpen] = React.useState(false);

  return (
    <>
      {!desktop && <Button onClick={() => setOpen(true)}>Open navigation</Button>}
      <Drawer
        variant={desktop ? 'permanent' : 'temporary'}
        open={desktop || open}
        onClose={() => setOpen(false)}
        ModalProps={{ keepMounted: true }}
      >
        <PrimaryNavigation currentPath="/overview" />
      </Drawer>
    </>
  );
}
```

For server-rendered apps, read the `useMediaQuery` guidance because the server may not know the viewport. If CSS alone can solve the layout change, prefer CSS breakpoints. Use a behavior query when the drawer truly changes interaction mode.

## Use semantic regions

Use landmarks such as `<header>`, `<nav>`, `<main>`, and `<footer>`. Provide one clear main region per page. Keep a skip link near the top so keyboard users can bypass repeated navigation.

```jsx
<a className="skip-link" href="#main-content">Skip to content</a>
<Header />
<main id="main-content" tabIndex={-1}>
  <PageContent />
</main>
```

Style the skip link so it becomes visible on focus; do not hide it from keyboard users.

## Router integration

MUI is independent from routing. Configure routes in your router and render MUI links as the router's link component according to that router's documentation. Avoid using a click handler on a `div` as navigation; a real anchor provides keyboard and browser behavior for free.

## Exercises

1. Create a header with a product name and profile link.
2. Build a navigation list of three real destinations and mark the current one.
3. Why should navigation use links instead of clickable `div` elements?
4. Add a skip link that moves focus to the main content.

### Answers

1. Compose `AppBar`, `Toolbar`, `Typography`, and an anchor-like `Button` or `Link`.
2. Map destinations to `ListItemButton component="a" href={...}` and set `selected` for the active path.
3. Anchors have native focus, keyboard activation, context-menu, and open-in-new-tab behavior.
4. Link to `#main-content` and give the `<main>` that ID with `tabIndex={-1}`; make the skip link visible on focus.

## Challenge: dashboard shell

Create a dashboard shell with a top bar, a primary navigation list, and a main area. On small screens provide a button to open a temporary drawer; on desktop keep the drawer permanent. Include an active route and a skip link.

### One possible solution

Use `AppBar` and `Toolbar` for the top bar. Render `Drawer` with `variant={desktop ? 'permanent' : 'temporary'}` and state for mobile `open`. Put `PrimaryNavigation` inside it. Add a skip link before the header and a `<main id="main-content" tabIndex={-1}>` after the shell. Connect the links to your router rather than hard-coding click handlers.

## Key points

- Use semantic landmarks and real links for navigation.
- Distinguish persistent desktop navigation from modal mobile navigation.
- Track the current route and expose it clearly.
- Provide a skip link and test keyboard focus.

## References

- [App Bar](https://mui.com/material-ui/react-app-bar/)
- [Drawer](https://mui.com/material-ui/react-drawer/)
- [List](https://mui.com/material-ui/react-list/)
- [Accessibility](https://mui.com/material-ui/guides/accessibility/)
