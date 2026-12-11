# 02 — React foundations for Material UI

MUI does not replace React. It gives React components a consistent visual design. To use those components well, you need a few React building blocks: JSX, props, state, events, conditional rendering, and lists.

## JSX is a description of UI

JSX looks like HTML inside JavaScript, but it is JavaScript syntax transformed by your build tool. Capitalized names usually refer to imported React components; lowercase names refer to HTML elements.

```jsx
import Button from '@mui/material/Button';

function Greeting() {
  const name = 'Sam';
  return (
    <section>
      <h1>Hello, {name}</h1>
      <Button variant="contained">Open profile</Button>
    </section>
  );
}
```

Use `{}` to place a JavaScript expression inside JSX. Expressions such as `name` or `2 + 2` work; statements such as `if (...) { ... }` do not go directly inside braces. For conditional UI, use a ternary or calculate a variable before `return`.

## Props pass data into components

Props are inputs. They let one component render different content without duplicating its structure.

```jsx
import Chip from '@mui/material/Chip';

function StatusChip({ label, color = 'default' }) {
  return <Chip label={label} color={color} size="small" />;
}

function OrderStatus() {
  return (
    <>
      <StatusChip label="Paid" color="success" />
      <StatusChip label="Waiting" color="warning" />
    </>
  );
}
```

The `{ label, color = 'default' }` syntax destructures props and supplies a default. MUI's `Chip` receives those values as its own props.

## Events connect UI to behavior

Pass a function to an event prop such as `onClick`. Do not call the function while rendering.

```jsx
import Button from '@mui/material/Button';

function SaveButton() {
  function save() {
    console.log('Saved');
  }

  return <Button onClick={save}>Save</Button>;
}
```

`onClick={save}` passes the function. `onClick={save()}` calls it immediately during render, which is usually a bug. Use an arrow function when the handler needs an argument: `onClick={() => remove(item.id)}`.

## State remembers changing values

Use React state when a value changes because of interaction. Updating a normal local variable does not ask React to render again.

```jsx
import * as React from 'react';
import Button from '@mui/material/Button';
import Typography from '@mui/material/Typography';

function LikeButton() {
  const [likes, setLikes] = React.useState(0);

  return (
    <>
      <Typography>You liked this {likes} times.</Typography>
      <Button onClick={() => setLikes((current) => current + 1)}>
        Like
      </Button>
    </>
  );
}
```

The setter schedules a render with the new value. The callback form `setLikes(current => current + 1)` is safe when the next value depends on the previous one.

## Conditional rendering

Use a condition to show a status message, loading indicator, or empty state.

```jsx
import Alert from '@mui/material/Alert';
import Button from '@mui/material/Button';

function SyncStatus({ synced }) {
  return synced
    ? <Alert severity="success">Everything is synced.</Alert>
    : <Button variant="contained">Sync now</Button>;
}
```

Use `&&` for a simple optional element, such as `{error && <Alert severity="error">{error}</Alert>}`. Avoid conditions that can evaluate to `0` if you do not want `0` rendered as text; write `{count > 0 && ...}`.

## Render lists with stable keys

React needs a stable `key` to match list items when the data changes. Use an ID from your data, not the array index when items can be reordered or removed.

```jsx
import List from '@mui/material/List';
import ListItem from '@mui/material/ListItem';
import ListItemText from '@mui/material/ListItemText';

const tasks = [
  { id: 't-1', title: 'Read the first chapter' },
  { id: 't-2', title: 'Build a button' },
];

function TaskList() {
  return (
    <List>
      {tasks.map((task) => (
        <ListItem key={task.id}>
          <ListItemText primary={task.title} />
        </ListItem>
      ))}
    </List>
  );
}
```

The `key` is for React and is not automatically passed as a prop to `ListItem`.

## Controlled input example

A controlled field gets its value from React state and updates that state in `onChange`.

```jsx
import * as React from 'react';
import TextField from '@mui/material/TextField';
import Typography from '@mui/material/Typography';

function NameForm() {
  const [name, setName] = React.useState('');
  return (
    <>
      <TextField
        label="Your name"
        value={name}
        onChange={(event) => setName(event.target.value)}
      />
      <Typography>Hello, {name || 'friend'}!</Typography>
    </>
  );
}
```

This pattern makes it easy to validate, transform, or submit the value. More form patterns appear in Chapter 12.

## Exercises

1. Make a `Welcome` component with a `name` prop and render it for two names.
2. Create a button that increases a number stored in state.
3. Render three MUI `Chip` components from an array. Give the items stable IDs and use them as keys.
4. Show an error `Alert` only when the `error` prop has text.

### Answers

1. `function Welcome({ name }) { return <Typography>Hello, {name}</Typography>; }`, then render `<Welcome name="Ari" />` and `<Welcome name="Lee" />`.
2. Initialize `const [count, setCount] = React.useState(0)` and use `onClick={() => setCount((value) => value + 1)}`.
3. Use `items.map((item) => <Chip key={item.id} label={item.label} />)` inside a fragment or stack.
4. Return `{error && <Alert severity="error">{error}</Alert>}`. If `error` may be `0`, use a clearer boolean such as `Boolean(error)`.

## Challenge: searchable welcome list

Render a list of people using MUI `List` and `ListItemText`. Add a `TextField` controlled by state. Filter names as the user types, without changing the original array.

### One possible solution

```jsx
import * as React from 'react';
import List from '@mui/material/List';
import ListItem from '@mui/material/ListItem';
import ListItemText from '@mui/material/ListItemText';
import TextField from '@mui/material/TextField';

const people = [
  { id: 1, name: 'Asha' },
  { id: 2, name: 'Ben' },
  { id: 3, name: 'Chandra' },
];

export default function PeopleSearch() {
  const [query, setQuery] = React.useState('');
  const visiblePeople = people.filter((person) =>
    person.name.toLowerCase().includes(query.toLowerCase()),
  );

  return (
    <>
      <TextField
        label="Search people"
        value={query}
        onChange={(event) => setQuery(event.target.value)}
      />
      <List>
        {visiblePeople.map((person) => (
          <ListItem key={person.id}>
            <ListItemText primary={person.name} />
          </ListItem>
        ))}
      </List>
    </>
  );
}
```

## Key points

- Props configure a component; state stores values that change over time.
- Event props receive functions. Pass handlers instead of calling them during render.
- Use stable IDs as list keys.
- Conditional rendering is useful for loading, error, and empty states.
- MUI components follow ordinary React rules.

## References

- [React: Describing the UI](https://react.dev/learn/describing-the-ui)
- [React: Adding Interactivity](https://react.dev/learn/adding-interactivity)
- [React: Rendering Lists](https://react.dev/learn/rendering-lists)
