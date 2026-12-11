# 03 — Components, props, and composition

A useful interface is rarely one giant component. Build small pieces that each have one clear job, then compose them into a page. Material UI is designed for this style: a card can contain typography and actions; a dialog can contain a title, content, and buttons.

## Start with component boundaries

A component should own a meaningful piece of UI or behavior. A `ProductCard` can display one product. A `ProductGrid` can arrange many cards. The page coordinates the data and layout.

```jsx
import Card from '@mui/material/Card';
import CardContent from '@mui/material/CardContent';
import Chip from '@mui/material/Chip';
import Typography from '@mui/material/Typography';

function ProductCard({ name, price, status }) {
  return (
    <Card>
      <CardContent>
        <Typography variant="h6" component="h2">{name}</Typography>
        <Typography color="text.secondary">${price.toFixed(2)}</Typography>
        <Chip label={status} size="small" sx={{ mt: 1 }} />
      </CardContent>
    </Card>
  );
}
```

This component does not fetch data or decide the whole page layout. Its props describe the product it displays.

## Children let callers provide content

The special `children` prop is the content placed between a component's opening and closing tags. It is useful for reusable layout wrappers.

```jsx
import Paper from '@mui/material/Paper';

function Section({ title, children }) {
  return (
    <Paper component="section" elevation={1} sx={{ p: 2 }}>
      <h2>{title}</h2>
      {children}
    </Paper>
  );
}

function AccountPage() {
  return (
    <Section title="Account details">
      <p>Update your contact information here.</p>
    </Section>
  );
}
```

The wrapper provides consistent structure; the caller chooses its contents. Use an MUI `Typography` heading in a real app if you want it to inherit the theme.

## Compose existing MUI components

Prefer combining existing components before creating a custom one. For example, `CardActionArea` makes a card's main area interactive while `CardActions` groups buttons.

```jsx
import Button from '@mui/material/Button';
import Card from '@mui/material/Card';
import CardActions from '@mui/material/CardActions';
import CardActionArea from '@mui/material/CardActionArea';
import CardContent from '@mui/material/CardContent';
import Typography from '@mui/material/Typography';

function CourseCard() {
  return (
    <Card>
      <CardActionArea component="a" href="/courses/mui">
        <CardContent>
          <Typography variant="h6" component="h2">MUI Basics</Typography>
          <Typography color="text.secondary">Learn by building.</Typography>
        </CardContent>
      </CardActionArea>
      <CardActions>
        <Button size="small" href="/courses/mui">Open course</Button>
      </CardActions>
    </Card>
  );
}
```

Avoid nesting a button inside another button-like interactive element. In the example the main card area is a link and the separate action is outside that area; for simple navigation, one link may be enough.

## Make reusable components configurable

Use explicit props for differences users need. MUI components already expose many useful props such as `color`, `size`, and `variant`.

```jsx
import Button from '@mui/material/Button';

function ActionButton({ children, emphasis = 'main', onClick }) {
  const variant = emphasis === 'main' ? 'contained' : 'outlined';
  return (
    <Button variant={variant} onClick={onClick}>
      {children}
    </Button>
  );
}
```

Then the page can write `<ActionButton>Save</ActionButton>` or `<ActionButton emphasis="quiet">Preview</ActionButton>`. Keep APIs small: do not add a prop for every possible CSS detail if `sx` is sufficient for one-off usage.

## Spread props carefully

A wrapper can pass through common MUI props, which preserves familiar options such as `disabled` and `fullWidth`.

```jsx
import Button from '@mui/material/Button';

function AppButton({ children, ...buttonProps }) {
  return (
    <Button variant="contained" {...buttonProps}>
      {children}
    </Button>
  );
}
```

The spread order matters. Props after `{...buttonProps}` override earlier props. Here a caller can override `variant`. If the wrapper must enforce a rule, place the enforced prop after the spread: `<Button {...buttonProps} variant="contained">`.

## Slots and nested content

Many MUI components have named subcomponents or slots. A `TextField` is a higher-level composition of label, input, helper text, and state. Use public props such as `label`, `helperText`, `error`, and `InputProps`/`slotProps` according to the API of your installed version. Avoid reaching into undocumented internal DOM structure.

```jsx
import TextField from '@mui/material/TextField';

function EmailField({ email, onEmailChange }) {
  return (
    <TextField
      label="Email address"
      type="email"
      value={email}
      onChange={(event) => onEmailChange(event.target.value)}
      helperText="We will send a confirmation link."
      fullWidth
    />
  );
}
```

For an icon at the start of a field, use the component's supported adornment API (`InputAdornment` with `InputProps` or current `slotProps` as documented for your installed version), instead of manually editing the rendered DOM.

## Lists of composed cards

A parent can arrange reusable cards without embedding all card details in one component.

```jsx
import Grid from '@mui/material/Grid';

const courses = [
  { id: 'mui', name: 'MUI Basics', price: 12.5, status: 'New' },
  { id: 'react', name: 'React Patterns', price: 18, status: 'Popular' },
];

function CourseCatalog() {
  return (
    <Grid container spacing={2}>
      {courses.map((course) => (
        <Grid key={course.id} size={{ xs: 12, sm: 6 }}>
          <ProductCard {...course} />
        </Grid>
      ))}
    </Grid>
  );
}
```

This uses the current Grid `size` API. If an older installed MUI major uses a different Grid API, follow the migration and component documentation for that version rather than mixing examples from different majors.

## Exercises

1. Create a `Notice` component that accepts `title`, `children`, and optional `severity`, then displays an MUI `Alert`.
2. Create a `ProfileCard` that accepts a person's name and role.
3. Build a reusable button wrapper that defaults to `outlined` but lets a caller pass `disabled`.
4. Explain why stable component boundaries help when a page has a list of many similar cards.

### Answers

1. Use `function Notice({ title, children, severity = 'info' }) { return <Alert severity={severity}><strong>{title}</strong><div>{children}</div></Alert>; }`.
2. Compose `Card`, `CardContent`, and `Typography`; use the props as text and avoid hard-coded names inside the reusable card.
3. Destructure `{ children, ...props }` and return `<Button variant="outlined" {...props}>{children}</Button>`. To force the variant, spread first and write `variant="outlined"` afterwards.
4. A small card component keeps markup and styling in one place. The list parent supplies data, so one visual change updates every card consistently.

## Challenge: course catalog

Create a reusable `CourseCard` with `title`, `description`, and `actionLabel` props. Compose six cards from an array. Each card should have one primary action and work when the array order changes.

### One possible solution

```jsx
import Button from '@mui/material/Button';
import Card from '@mui/material/Card';
import CardActions from '@mui/material/CardActions';
import CardContent from '@mui/material/CardContent';
import Grid from '@mui/material/Grid';
import Typography from '@mui/material/Typography';

function CourseCard({ title, description, actionLabel }) {
  return (
    <Card>
      <CardContent>
        <Typography variant="h6" component="h2">{title}</Typography>
        <Typography color="text.secondary">{description}</Typography>
      </CardContent>
      <CardActions>
        <Button>{actionLabel}</Button>
      </CardActions>
    </Card>
  );
}

const courses = Array.from({ length: 6 }, (_, index) => ({
  id: `course-${index + 1}`,
  title: `Course ${index + 1}`,
  description: 'A short, practical course description.',
  actionLabel: 'View course',
}));

export default function CourseCatalog() {
  return (
    <Grid container spacing={2}>
      {courses.map((course) => (
        <Grid key={course.id} size={{ xs: 12, sm: 6, md: 4 }}>
          <CourseCard {...course} />
        </Grid>
      ))}
    </Grid>
  );
}
```

## Key points

- Compose small components with clear responsibilities.
- Use `children` for content that belongs inside a reusable wrapper.
- Prefer documented MUI props and slots over DOM manipulation.
- Use stable keys when rendering component lists.
- Be deliberate about prop spread order when wrapping MUI components.

## References

- [Composition](https://mui.com/material-ui/guides/composition/)
- [Card](https://mui.com/material-ui/react-card/)
- [Text Field](https://mui.com/material-ui/react-text-field/)
