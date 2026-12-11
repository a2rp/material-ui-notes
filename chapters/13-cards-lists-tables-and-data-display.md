# 13 — Cards, lists, tables, and data display

Choose a data component based on the shape of the information. Cards summarize an item, lists show a sequence of related items, and tables compare values across rows and columns.

## Cards summarize one item

```jsx
import Card from '@mui/material/Card';
import CardContent from '@mui/material/CardContent';
import CardActions from '@mui/material/CardActions';
import Button from '@mui/material/Button';
import Typography from '@mui/material/Typography';

function MetricCard({ title, value, note }) {
  return (
    <Card>
      <CardContent>
        <Typography color="text.secondary">{title}</Typography>
        <Typography variant="h4" component="p">{value}</Typography>
        <Typography variant="body2">{note}</Typography>
      </CardContent>
      <CardActions><Button size="small">Details</Button></CardActions>
    </Card>
  );
}
```

Keep each card's purpose clear. A card should not become a pile of unrelated controls and text.

## Lists for repeated items

```jsx
import List from '@mui/material/List';
import ListItem from '@mui/material/ListItem';
import ListItemText from '@mui/material/ListItemText';
import Divider from '@mui/material/Divider';

const messages = [
  { id: 'm1', sender: 'Ari', subject: 'Welcome to the team' },
  { id: 'm2', sender: 'Bo', subject: 'Review the draft' },
];

<List>
  {messages.map((message, index) => (
    <ListItem key={message.id} divider={index < messages.length - 1}>
      <ListItemText primary={message.subject} secondary={`From ${message.sender}`} />
    </ListItem>
  ))}
</List>
```

Use stable keys. If a list item is clickable, use `ListItemButton` and make the action or link clear.

## Tables for comparisons

A semantic table has a header and body. Use `TableCell` elements in the correct section, and provide a caption or accessible name when the table's purpose is not clear from a nearby heading.

```jsx
import Paper from '@mui/material/Paper';
import Table from '@mui/material/Table';
import TableBody from '@mui/material/TableBody';
import TableCell from '@mui/material/TableCell';
import TableContainer from '@mui/material/TableContainer';
import TableHead from '@mui/material/TableHead';
import TableRow from '@mui/material/TableRow';

const rows = [
  { id: 1, name: 'Notebook', quantity: 4, price: 5.5 },
  { id: 2, name: 'Pen', quantity: 10, price: 1.25 },
];

function InventoryTable() {
  return (
    <TableContainer component={Paper}>
      <Table size="small" aria-label="Inventory">
        <TableHead>
          <TableRow>
            <TableCell>Product</TableCell>
            <TableCell align="right">Quantity</TableCell>
            <TableCell align="right">Price</TableCell>
          </TableRow>
        </TableHead>
        <TableBody>
          {rows.map((row) => (
            <TableRow key={row.id} hover>
              <TableCell component="th" scope="row">{row.name}</TableCell>
              <TableCell align="right">{row.quantity}</TableCell>
              <TableCell align="right">${row.price.toFixed(2)}</TableCell>
            </TableRow>
          ))}
        </TableBody>
      </Table>
    </TableContainer>
  );
}
```

Align numbers consistently. On narrow screens, decide whether to scroll the table horizontally, hide lower-priority columns, or present a card/list view. Do not force a wide table to squeeze into unreadable columns.

## Sorting a small in-memory table

For a small data set, you can sort rows in React. Copy before sorting because `Array.prototype.sort()` mutates its array.

```jsx
const sortedRows = [...rows].sort((a, b) => a.name.localeCompare(b.name));
```

For larger datasets, server-side paging and sorting may be necessary; the UI must send the sort and page state to the server and handle loading and failures.

## Loading and empty states

Use `Skeleton` while data is loading and an explanatory empty state when there are no records.

```jsx
import Skeleton from '@mui/material/Skeleton';
import Typography from '@mui/material/Typography';

if (loading) return <Skeleton variant="rounded" height={120} />;
if (items.length === 0) return <Typography>No products yet. Add one to begin.</Typography>;
```

A blank area gives no clue whether data is loading, missing, or broken.

## Exercises

1. Decide whether a product catalog, inbox, and monthly sales comparison should use cards, a list, or a table.
2. Add a table caption or accessible label and right-align a numeric column.
3. Why should a sort operation copy an array first?
4. Write a helpful empty state for a task list.

### Answers

1. Catalog items are often cards; inbox messages are a list; monthly comparisons are usually a table or chart.
2. Use `<Table aria-label="Quarterly sales">` or a `<caption>`, then `align="right"` on numeric cells.
3. `.sort()` mutates the original array. Copying avoids unexpectedly changing React state or shared data.
4. Example: “No tasks yet. Choose Add task to create your first one.”

## Challenge: order summary

Create an order table with product, quantity, and subtotal; show loading and empty states. Format currency consistently and make it scroll safely on a narrow viewport.

### One possible solution

Wrap `Table` in `TableContainer` and map rows using stable IDs. Render a `Skeleton` when loading and a `Typography` empty message when the array is empty. For each subtotal, calculate `quantity * unitPrice` and format with `Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' })`. Set the container's `overflowX: 'auto'` if the table needs horizontal scrolling.

## Key points

- Cards summarize; lists sequence; tables compare.
- Keep tables semantic and give them an accessible name.
- Plan a narrow-screen strategy for wide data.
- Display loading, empty, error, and populated states.

## References

- [Card](https://mui.com/material-ui/react-card/)
- [List](https://mui.com/material-ui/react-list/)
- [Table](https://mui.com/material-ui/react-table/)
- [Skeleton](https://mui.com/material-ui/react-skeleton/)
