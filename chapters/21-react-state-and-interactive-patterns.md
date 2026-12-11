# 21 — React state and interactive patterns

MUI controls display and emit events; React owns application state. Keep state close to the components that need it, and pass values and handlers down through props.

## Store the smallest necessary state

Avoid storing values you can calculate from existing state. For example, store the search query and derive filtered results instead of storing both query and results.

```jsx
const [query, setQuery] = React.useState('');
const visibleTasks = tasks.filter((task) =>
  task.title.toLowerCase().includes(query.toLowerCase()),
);
```

Derived values stay synchronized automatically and reduce bugs.

## Lift shared state to a common parent

If two sibling components need the same value, keep it in their closest shared parent and pass it down.

```jsx
function SearchPage({ tasks }) {
  const [query, setQuery] = React.useState('');
  const visibleTasks = tasks.filter((task) =>
    task.title.toLowerCase().includes(query.toLowerCase()),
  );

  return (
    <>
      <SearchField value={query} onChange={setQuery} />
      <TaskList tasks={visibleTasks} />
    </>
  );
}

function SearchField({ value, onChange }) {
  return (
    <TextField
      label="Search tasks"
      value={value}
      onChange={(event) => onChange(event.target.value)}
    />
  );
}
```

The parent owns the data and filtering; each child owns only its display responsibility.

## Controlled selection

A controlled component receives its value from React and sends changes back through a handler.

```jsx
const [tab, setTab] = React.useState(0);

<Tabs value={tab} onChange={(_, nextTab) => setTab(nextTab)} aria-label="Account sections">
  <Tab label="Profile" />
  <Tab label="Security" />
</Tabs>
```

Check the component API for its event signature. Some MUI components pass the new value as the second argument; others use `event.target.value`.

## Async actions and state transitions

For an async save, represent loading, success, and error explicitly.

```jsx
const [status, setStatus] = React.useState('idle');
const [error, setError] = React.useState('');

async function handleSave() {
  setStatus('loading');
  setError('');
  try {
    await saveSettings();
    setStatus('success');
  } catch {
    setError('Settings could not be saved. Try again.');
    setStatus('error');
  }
}
```

Render a disabled button while loading, a `Snackbar` for success, and a persistent `Alert` for error. Reset status when the user edits the data again if that matches the product behavior.

## Avoid stale updates

When the next state depends on previous state, use the updater function:

```jsx
setSelectedIds((current) => [...current, id]);
setCount((current) => current + 1);
```

For arrays, create a new array rather than mutating state in place. Use `filter` to remove items and `map` to update one item.

## Effects are for synchronization

Use `useEffect` to synchronize with something outside React, such as a subscription or network request. Do not use an effect to calculate filtered data that can be derived during render. For data fetching, use your framework or data-fetching library when available, and handle cancellation or stale responses.

## Exercises

1. A page stores both `query` and `filteredTasks`. Which one can be derived?
2. Create a controlled MUI `Tabs` selection.
3. Name three states for an async save action.
4. Update one item in a state array without mutating it.

### Answers

1. `filteredTasks` can be derived from `query` and the source task array.
2. Store `tab` with `useState`, pass it as `Tabs value`, and update from the second `onChange` argument.
3. Loading, success, and error (often with an initial idle state).
4. Use `setItems((current) => current.map((item) => item.id === id ? { ...item, done: true } : item))`.

## Challenge: task manager

Create a task list with a controlled search field, checkbox to mark a task done, and a delete button. Keep the source array in the parent, derive visible tasks, and update immutably. Show an empty message when there are no matches.

### One possible solution outline

Store `tasks` and `query` in the parent. Derive `visibleTasks` with `filter`. Give each task a stable ID. For a checkbox, map the array and replace only the matching task with a copied object. For delete, filter out the matching ID. Render `ListItem` controls and show `Typography` when `visibleTasks.length === 0`.

## Key points

- Store the minimum state and derive the rest.
- Lift shared state to a common parent.
- Follow each component's event signature.
- Update arrays and objects immutably.
- Make async loading, success, and failure visible.

## References

- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [React: Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [React: Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
