# 26 — Capstone: responsive admin dashboard

In this capstone, combine layout, theme, navigation, data display, responsive design, and feedback into one small dashboard. The example uses static data so you can focus on the interface. Replace it with an API only after the UI behavior is clear.

## Requirements

The finished screen should include:

- A branded app bar with a mobile navigation button.
- A permanent navigation drawer on desktop and temporary drawer on mobile.
- A page heading, summary cards, and a searchable activity table.
- A clear empty state and a snackbar after creating a report.
- Semantic page regions and labels for icon-only controls.

## Complete single-file example

Save this as `src/App.jsx` in a React app with Material UI and `@mui/icons-material` installed. The current Grid API uses responsive `size` values.

```jsx
import * as React from 'react';
import AddIcon from '@mui/icons-material/Add';
import MenuIcon from '@mui/icons-material/Menu';
import AppBar from '@mui/material/AppBar';
import Button from '@mui/material/Button';
import Box from '@mui/material/Box';
import Card from '@mui/material/Card';
import CardContent from '@mui/material/CardContent';
import Container from '@mui/material/Container';
import CssBaseline from '@mui/material/CssBaseline';
import Drawer from '@mui/material/Drawer';
import Grid from '@mui/material/Grid';
import IconButton from '@mui/material/IconButton';
import List from '@mui/material/List';
import ListItemButton from '@mui/material/ListItemButton';
import ListItemText from '@mui/material/ListItemText';
import Paper from '@mui/material/Paper';
import Snackbar from '@mui/material/Snackbar';
import Stack from '@mui/material/Stack';
import Table from '@mui/material/Table';
import TableBody from '@mui/material/TableBody';
import TableCell from '@mui/material/TableCell';
import TableContainer from '@mui/material/TableContainer';
import TableHead from '@mui/material/TableHead';
import TableRow from '@mui/material/TableRow';
import TextField from '@mui/material/TextField';
import Toolbar from '@mui/material/Toolbar';
import Typography from '@mui/material/Typography';
import { createTheme, ThemeProvider, useTheme } from '@mui/material/styles';
import useMediaQuery from '@mui/material/useMediaQuery';

const theme = createTheme({
  palette: { primary: { main: '#2457c5' } },
  shape: { borderRadius: 10 },
});

const navItems = ['Overview', 'Reports', 'Customers', 'Settings'];
const initialRows = [
  { id: 1, customer: 'Ari Patel', action: 'Created a workspace', date: 'Today' },
  { id: 2, customer: 'Mina Chen', action: 'Updated billing details', date: 'Yesterday' },
  { id: 3, customer: 'Bo Rivera', action: 'Invited a teammate', date: 'Yesterday' },
];

function SummaryCard({ label, value, detail }) {
  return (
    <Card>
      <CardContent>
        <Typography color="text.secondary">{label}</Typography>
        <Typography variant="h4" component="p">{value}</Typography>
        <Typography variant="body2">{detail}</Typography>
      </CardContent>
    </Card>
  );
}

function DashboardContent() {
  const theme = useTheme();
  const desktop = useMediaQuery(theme.breakpoints.up('md'));
  const [drawerOpen, setDrawerOpen] = React.useState(false);
  const [section, setSection] = React.useState('Overview');
  const [query, setQuery] = React.useState('');
  const [rows, setRows] = React.useState(initialRows);
  const [noticeOpen, setNoticeOpen] = React.useState(false);

  const visibleRows = rows.filter((row) =>
    `${row.customer} ${row.action}`.toLowerCase().includes(query.toLowerCase()),
  );

  function addReport() {
    setRows((current) => [
      { id: Date.now(), customer: 'You', action: 'Created a new report', date: 'Just now' },
      ...current,
    ]);
    setNoticeOpen(true);
  }

  return (
    <>
      <CssBaseline />
      <AppBar position="fixed" sx={{ zIndex: (currentTheme) => currentTheme.zIndex.drawer + 1 }}>
        <Toolbar>
          {!desktop && (
            <IconButton
              color="inherit"
              edge="start"
              aria-label="Open navigation"
              onClick={() => setDrawerOpen(true)}
              sx={{ mr: 2 }}
            >
              <MenuIcon />
            </IconButton>
          )}
          <Typography variant="h6" component="div" sx={{ flexGrow: 1 }}>
            Northstar Admin
          </Typography>
          <Button color="inherit" onClick={() => setSection('Settings')}>Settings</Button>
        </Toolbar>
      </AppBar>

      <Drawer
        variant={desktop ? 'permanent' : 'temporary'}
        open={desktop || drawerOpen}
        onClose={() => setDrawerOpen(false)}
        ModalProps={{ keepMounted: true }}
        sx={{
          width: 240,
          flexShrink: 0,
          '& .MuiDrawer-paper': {
            width: 240,
            boxSizing: 'border-box',
            mt: '64px',
            height: 'calc(100% - 64px)',
          },
        }}
      >
        <List component="nav" aria-label="Primary navigation">
          {navItems.map((item) => (
            <ListItemButton
              key={item}
              selected={section === item}
              onClick={() => {
                setSection(item);
                setDrawerOpen(false);
              }}
            >
              <ListItemText primary={item} />
            </ListItemButton>
          ))}
        </List>
      </Drawer>

      <Box component="main" sx={{ ml: { md: '240px' }, minWidth: 0 }}>
        <Toolbar />
        <Container maxWidth="xl" sx={{ py: 4 }}>
          <Stack spacing={3}>
            <Stack
              direction={{ xs: 'column', sm: 'row' }}
              spacing={2}
              alignItems={{ xs: 'stretch', sm: 'center' }}
            >
              <Box sx={{ flexGrow: 1 }}>
                <Typography variant="h4" component="h1">{section}</Typography>
                <Typography color="text.secondary">A quick view of your workspace.</Typography>
              </Box>
              <Button variant="contained" startIcon={<AddIcon aria-hidden="true" />} onClick={addReport}>
                Add report
              </Button>
            </Stack>

            <Grid container spacing={2}>
              <Grid size={{ xs: 12, sm: 4 }}><SummaryCard label="Customers" value="1,284" detail="Across all plans" /></Grid>
              <Grid size={{ xs: 12, sm: 4 }}><SummaryCard label="Monthly revenue" value="$24,860" detail="Updated today" /></Grid>
              <Grid size={{ xs: 12, sm: 4 }}><SummaryCard label="Open tasks" value="18" detail="4 due this week" /></Grid>
            </Grid>

            <Paper sx={{ p: 2 }}>
              <Stack spacing={2}>
                <Typography variant="h6" component="h2">Recent activity</Typography>
                <TextField
                  label="Search activity"
                  size="small"
                  value={query}
                  onChange={(event) => setQuery(event.target.value)}
                  fullWidth
                />
                {visibleRows.length === 0 ? (
                  <Typography role="status" color="text.secondary">
                    No activity matches that search.
                  </Typography>
                ) : (
                  <TableContainer sx={{ overflowX: 'auto' }}>
                    <Table aria-label="Recent activity">
                      <TableHead>
                        <TableRow>
                          <TableCell>Customer</TableCell>
                          <TableCell>Activity</TableCell>
                          <TableCell>Date</TableCell>
                        </TableRow>
                      </TableHead>
                      <TableBody>
                        {visibleRows.map((row) => (
                          <TableRow key={row.id} hover>
                            <TableCell component="th" scope="row">{row.customer}</TableCell>
                            <TableCell>{row.action}</TableCell>
                            <TableCell>{row.date}</TableCell>
                          </TableRow>
                        ))}
                      </TableBody>
                    </Table>
                  </TableContainer>
                )}
              </Stack>
            </Paper>
          </Stack>
        </Container>
      </Box>

      <Snackbar
        open={noticeOpen}
        autoHideDuration={3500}
        onClose={() => setNoticeOpen(false)}
        message="Report created"
      />
    </>
  );
}

export default function App() {
  return (
    <ThemeProvider theme={theme}>
      <DashboardContent />
    </ThemeProvider>
  );
}
```

## Understand the design

- The theme is created once outside the page component.
- `useMediaQuery` changes drawer behavior, not merely decoration.
- Search results are derived from `rows` and `query`.
- New rows are added immutably with a functional state update.
- The table has semantic headers, stable row keys, and a narrow-screen scroll strategy.
- The temporary drawer closes after choosing a section.

For a production dashboard, replace static values with API data and add loading, error, empty, and authorization states. Use a router for real page navigation. Use real dates and currency formatting rather than hard-coded sample text.

## Exercises

1. Add an error state for when the activity API fails.
2. Format the monthly revenue with `Intl.NumberFormat`.
3. Add a selected route indication and `aria-current` to the active navigation link.
4. Test the drawer and search using only the keyboard.

### Answers

1. Store an error result and render a persistent `Alert` with a retry action; do not display the failure as an empty list.
2. Use `new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(24860)`.
3. Render links through the router and set `aria-current="page"` on the link whose route matches the current location.
4. Tab to the menu button, open it, move through navigation, activate an item, then tab through search and table controls while checking visible focus.

## Challenge: extend the dashboard

Add a status filter and a second table column for status. Keep search and filter state in React, derive the visible rows, and include an empty state when no rows match.

### One possible solution outline

Add `status` to each row, store `statusFilter` in state, and filter with both conditions: text match and either `statusFilter === 'all'` or `row.status === statusFilter`. Add a labeled MUI `Select` or `ToggleButtonGroup`. Derive visible rows during render rather than storing a second copy of the data.

## Key points

- Compose the capstone from small reusable pieces.
- Use responsive behavior intentionally and test it on real widths.
- Keep state minimal and updates immutable.
- Add production data handling, route integration, and accessibility checks before shipping.

## References

- [Grid](https://mui.com/material-ui/react-grid/)
- [Drawer](https://mui.com/material-ui/react-drawer/)
- [Table](https://mui.com/material-ui/react-table/)
- [Responsive design](https://mui.com/material-ui/customization/breakpoints/)

