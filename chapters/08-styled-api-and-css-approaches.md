# 08 — The `styled` API and CSS approaches

Use the `sx` prop for small local changes. Use `styled()` when you need a named reusable visual component, and use a stylesheet when styles are large or shared with non-MUI markup. The right choice depends on where the style belongs.

## Create a reusable styled component

Import `styled` from MUI's styling entry point and pass it a component or HTML tag.

```jsx
import { styled } from '@mui/material/styles';
import Paper from '@mui/material/Paper';

const NoticeSurface = styled(Paper)(({ theme }) => ({
  padding: theme.spacing(2),
  borderLeft: `4px solid ${theme.palette.primary.main}`,
  borderRadius: theme.shape.borderRadius,
}));

function Notice() {
  return <NoticeSurface>Saved successfully.</NoticeSurface>;
}
```

The style callback receives the active theme. The resulting component can be reused without copying the style object.

## Variants from props

A styled component can vary its styles by prop. Use an explicit prop and avoid forwarding a custom styling prop to a DOM element.

```jsx
import { styled } from '@mui/material/styles';

const StatusDot = styled('span', {
  shouldForwardProp: (prop) => prop !== 'status',
})(({ theme, status }) => ({
  display: 'inline-block',
  width: 10,
  height: 10,
  borderRadius: '50%',
  backgroundColor:
    status === 'online' ? theme.palette.success.main : theme.palette.grey[500],
}));

<StatusDot status="online" aria-label="Online" />
```

The custom `status` prop controls CSS and is filtered so it is not emitted as an invalid HTML attribute. For a standalone status indicator, accessible text may be clearer than an unlabeled dot.

## Style MUI component slots

MUI components expose documented slots and classes. You can use `styled()` around an MUI component and target its stable documented class names or state classes.

```jsx
import Chip from '@mui/material/Chip';
import { styled } from '@mui/material/styles';

const EmphasisChip = styled(Chip)(({ theme }) => ({
  fontWeight: theme.typography.fontWeightBold,
  '& .MuiChip-label': { paddingInline: theme.spacing(1.5) },
}));
```

Use documented global class names from the API docs; generated hashes are implementation details and can change.

## CSS modules and plain CSS

A CSS module is useful when the style is extensive or needs to apply to ordinary HTML elements.

```css
/* ProfilePanel.module.css */
.panel {
  display: grid;
  gap: 1rem;
  max-width: 48rem;
}

@media (min-width: 900px) {
  .panel { grid-template-columns: 16rem 1fr; }
}
```

```jsx
import Box from '@mui/material/Box';
import styles from './ProfilePanel.module.css';

<Box className={styles.panel}>...</Box>
```

Combining CSS modules with MUI is fine. Use MUI theme tokens where possible so the design remains coordinated; CSS variables can be used when your setup exposes them.

## Global styles

`GlobalStyles` is appropriate for truly global rules, such as a custom font face or page-wide defaults. Avoid using it to override every MUI component; theme component overrides are a better home for shared component defaults.

```jsx
import GlobalStyles from '@mui/material/GlobalStyles';

<GlobalStyles styles={{
  '*, *::before, *::after': { boxSizing: 'border-box' },
  'html, body, #root': { minHeight: '100%' },
}} />
```

`CssBaseline` already supplies many useful baseline rules. Add global styles only for requirements your app actually has.

## Pick a styling approach

- `sx`: local, short, theme-aware style.
- `styled()`: named reusable styled component or prop-driven style.
- Theme overrides: shared defaults for an MUI component across the app.
- CSS modules: larger or non-MUI styles scoped to a component.
- Global styles: a small number of app-wide rules.

Avoid mixing several approaches for the same one-off rule. Multiple styling systems can make precedence hard to understand.

## Exercises

1. Convert a repeated `Paper` style into a named `styled(Paper)` component.
2. Create a styled `span` with a custom `tone` prop and prevent that prop from reaching the DOM.
3. Give one reason to choose a CSS module over `sx`.
4. Why should generated class hashes not be targeted in CSS?

### Answers

1. Use `const Panel = styled(Paper)(({ theme }) => ({ padding: theme.spacing(2), border: `1px solid ${theme.palette.divider}` }));` and reuse `<Panel>`.
2. Use `styled('span', { shouldForwardProp: (prop) => prop !== 'tone' })(({ theme, tone }) => ({ color: theme.palette[tone].main }));` after restricting `tone` to known palette keys in real code.
3. A CSS module can be clearer for larger styles, complex media queries, or styling non-MUI elements.
4. Hashes are generated implementation details and may change between builds or library versions.

## Challenge: reusable status badge

Create a `StatusBadge` that displays “Active” or “Paused”, uses success or warning styling, and can be reused in multiple pages. Use a public MUI component and a prop rather than duplicating markup.

### One possible solution

```jsx
import Chip from '@mui/material/Chip';

function StatusBadge({ active }) {
  return (
    <Chip
      label={active ? 'Active' : 'Paused'}
      color={active ? 'success' : 'warning'}
      size="small"
      variant={active ? 'filled' : 'outlined'}
    />
  );
}
```

For more elaborate custom styling, wrap `Chip` with `styled()` and use the theme. Keep the text label so status is not conveyed by color alone.

## Key points

- `styled()` creates named, reusable styled components.
- Filter custom style props from DOM elements.
- Use documented MUI classes and slots, not generated hash names.
- Use CSS modules for larger scoped styles and global CSS only for global rules.
- Keep styling decisions consistent and theme-aware.

## References

- [The `styled()` utility](https://mui.com/system/styled/)
- [Customization and overrides](https://mui.com/material-ui/customization/how-to-customize/)
- [Global CSS](https://mui.com/material-ui/customization/how-to-customize/#4-global-css-override)
