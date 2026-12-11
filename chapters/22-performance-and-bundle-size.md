# 22 — Performance and bundle size

A fast interface is a product feature. Start by measuring what is slow, then improve the part users actually wait for. Avoid optimizing code based only on guesses.

## Import components clearly

Prefer direct component imports. They are easy to scan and can improve development startup time, especially for icons.

```jsx
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
import DeleteIcon from '@mui/icons-material/Delete';
```

Avoid importing the entire icon library. Modern bundlers can tree-shake production code, but large barrel imports may slow development rebuilds. Follow the current MUI bundle-size guide for your bundler.

## Keep render work small

Render only what the screen needs. For long lists, use pagination or virtualization. MUI X Data Grid virtualizes rows; a plain `map` of tens of thousands of complex cards can make scrolling slow.

```jsx
const visibleRows = rows.slice(page * pageSize, (page + 1) * pageSize);
```

For a real app, let the server return one page if the whole dataset is large.

## Preserve stable references where it matters

Data Grid columns, context values, and expensive derived computations may need stable references. Use `useMemo` or `useCallback` when you have measured a real issue or when a component's API depends on stable identity; do not wrap every value automatically.

```jsx
const columns = React.useMemo(() => [
  { field: 'name', headerName: 'Name', flex: 1 },
  { field: 'state', headerName: 'State', width: 120 },
], []);
```

If a value does not depend on component state, defining it outside the component may be simpler than memoizing it.

## Lazy-load large optional screens

Code splitting can keep rarely used screens out of the initial bundle. Use your framework/router's lazy loading pattern for reports, editors, or admin-only views. Show a useful loading fallback and handle load errors.

## Use production builds to measure

Development mode has extra checks and different performance characteristics. Build the production bundle and inspect its size and runtime using the tooling for your framework. Measure page load, interaction responsiveness, and large data scrolling on representative devices.

## Image, font, and CSS costs

Use appropriately sized images, avoid loading weights of fonts you never use, and limit oversized animation assets. Keep custom styles targeted. CSS variables and themes help reuse values, but do not eliminate the need to inspect the final output.

## Exercises

1. Replace a barrel icon import with a direct import.
2. Explain why a simple `map` over 50,000 rows may be slow.
3. Should every component use `useMemo`? Why?
4. Name two ways to measure actual production performance.

### Answers

1. Use `import DeleteIcon from '@mui/icons-material/Delete';`.
2. The browser must create and manage many DOM nodes and React elements; use paging or virtualization for large data.
3. No. Memoization adds complexity and only helps in specific cases. Measure first and preserve stable references where an API requires them.
4. Build and inspect the production bundle; measure load and interaction performance on representative devices; use browser performance tools.

## Challenge: optimize a slow catalog

A catalog renders 8,000 cards and imports a large collection of icons. Propose a prioritized fix list.

### One possible solution

1. Replace barrel icon imports with direct imports.
2. Add server-side pagination or a virtualized grid so only visible records render.
3. Measure production bundle and interaction time before and after.
4. Lazy-load rarely used detail screens.
5. Keep row/card definitions and expensive calculations stable only where profiling shows benefit.

## Key points

- Measure before optimizing.
- Prefer direct imports and avoid importing unused icons.
- Paginate or virtualize large collections.
- Memoize only when needed or required for stable API inputs.
- Test production builds on realistic devices and data.

## References

- [Minimizing bundle size](https://mui.com/material-ui/guides/minimizing-bundle-size/)
- [Data Grid virtualization](https://mui.com/x/react-data-grid/virtualization/)
- [React performance](https://react.dev/learn/render-and-commit)
