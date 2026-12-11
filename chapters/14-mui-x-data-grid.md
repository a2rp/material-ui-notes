# 14 — MUI X Data Grid

Use a regular MUI `Table` for a simple data comparison. Use MUI X Data Grid when people need interactive features such as sorting, filtering, pagination, row selection, or editing across a larger set of records.

## Install the Community package

The Data Grid is a separate MUI X package. Install it alongside Material UI and the styling engine:

```bash
npm install @mui/x-data-grid @mui/material @emotion/react @emotion/styled
```

MUI X also offers Pro and Premium packages with additional features. Check the current feature matrix and license terms before choosing a paid tier.

## Rows and columns

Each row needs a unique identifier. By default the grid looks for an `id` property; for other keys, use `getRowId`.

```jsx
import { DataGrid } from '@mui/x-data-grid';';

const columns = [
  { field: 'name', headerName: 'Customer', flex: 1, minWidth: 160 },
  { field: 'status', headerName: 'Status', width: 130 },
  { field: 'orders', headerName: 'Orders', type: 'number', width: 110 },
];

const rows = [
  { id: 1, name: 'Ari Patel', status: 'Active', orders: 12 },
  { id: 2, name: 'Mina Chen', status: 'New', orders: 3 },
];

function CustomersGrid() {
  return (
    <div style={{ height: 360, width: '100%' }}>
      <DataGrid
        rows={rows}
        columns={columns}
        initialState={{ pagination: { paginationModel: { pageSize: 5, page: 0 } } }}
        pageSizeOptions={[5, 10]}
        checkboxSelection
        disableRowSelectionOnClick
      />
    </div>
  );
}
```

A grid needs a parent with a measurable height. Without one, it may collapse or fail to size as expected. `flex` lets a column use remaining horizontal space; `minWidth` helps prevent unreadable labels.

## Keep columns stable

Define static columns outside the component or memoize dynamic columns. Recreating the column array every render can reset state or cause extra work.

```jsx
const columns = [
  { field: 'name', headerName: 'Name', flex: 1 },
  { field: 'email', headerName: 'Email', flex: 1, minWidth: 180 },
];
```

For a cell that needs custom rendering, use the documented `renderCell` callback and return React elements. Make sure interactive controls inside cells remain keyboard accessible.

## Server-side data

For large datasets, the browser should not download every record just to show one page. Control pagination, filtering, and sorting in React state and send changes to your API. Set the corresponding `paginationMode`, `sortingMode`, or `filterMode` to `server`, then load rows based on the model. Handle loading and errors visibly. Do not assume client-side pagination protects data or access control.

## Select rows and act safely

`checkboxSelection` allows selecting rows. When the user selects rows, show how many are selected and be careful with bulk actions. A delete action should explain which records it will affect and provide confirmation or an undo path where appropriate.

## Accessibility and keyboard use

The grid provides keyboard interaction patterns, but your column labels, custom cells, and actions still need good names. Test with keyboard only: move between cells, use buttons in cells, and confirm focus remains visible. For small or simple tables, a native semantic table may be easier for all users.

## Exercises

1. Install the Community Data Grid and render rows with unique IDs.
2. Give a name column flexible width and a numeric column right-aligned or typed as numeric.
3. Why does the grid need a sized parent container?
4. Explain when to use server-side pagination.

### Answers

1. Install `@mui/x-data-grid`, define `columns` and `rows`, then render `<DataGrid rows={rows} columns={columns} />` inside a container with height.
2. Set `flex: 1` and `minWidth` on the name column; define the numeric column with `type: 'number'`.
3. The grid calculates its viewport from the parent dimensions. A zero-height parent leaves no visible area for rows.
4. When the full dataset is large or access/performance requires paging at the API. Fetch only the requested page and secure the API independently.

## Challenge: customer directory

Build a customer grid with name, email, account state, and order count. Add pagination and row selection. Then outline how you would load a single server page when a user changes page.

### One possible solution

Use four columns, ensure every customer has a unique `id`, put the grid in a fixed-height responsive container, and enable `checkboxSelection`. For remote paging, store `paginationModel` with `page` and `pageSize`, set `paginationMode="server"`, handle `onPaginationModelChange`, fetch the matching records, and provide `rowCount` from the server. Show loading and error states and do not embed secrets in client code.

## Key points

- Data Grid is a separate MUI X package; check licensing for advanced features.
- Rows need stable IDs and the grid needs a parent height.
- Keep column definitions stable.
- Use server modes when data should be loaded page by page.
- Test keyboard navigation and custom cell actions.

## References

- [MUI X Data Grid](https://mui.com/x/react-data-grid/)
- [Data Grid quickstart](https://mui.com/x/react-data-grid/quickstart/)
- [Pagination](https://mui.com/x/react-data-grid/pagination/)
