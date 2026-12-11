# 11 — Buttons, links, and user actions

A clear control tells people what will happen. Use a button to perform an action and a link to navigate. MUI provides both basic and specialized controls.

## Button variants and colors

```jsx
import Button from '@mui/material/Button';

<Button variant="contained">Create project</Button>
<Button variant="outlined">Save draft</Button>
<Button variant="text">Cancel</Button>
<Button color="error" variant="outlined">Delete</Button>
```

Use the contained style for the main action in a group, not every action. Use color to reinforce meaning, while keeping the text label clear.

## Button props

Buttons can be disabled, full width, or rendered as links.

```jsx
<Button disabled>Not available yet</Button>
<Button fullWidth variant="contained">Continue</Button>
<Button component="a" href="/docs" variant="outlined">Read docs</Button>
```

If your app uses a routing library, use its documented link integration. For external links, consider a clear destination and appropriate security attributes if opening a new tab.

## Button actions and form types

An action button can use `onClick`. Inside a form, set the type explicitly so the intent is clear.

```jsx
function Actions() {
  function save() {
    console.log('Saved');
  }
  return <Button type="button" onClick={save}>Save</Button>;
}
```

```jsx
<form onSubmit={handleSubmit}>
  <Button type="submit" variant="contained">Submit</Button>
  <Button type="button" onClick={reset}>Reset</Button>
</form>
```

Explicit types help prevent an ordinary action from submitting a form accidentally.

## Icon buttons

Use `IconButton` when the action is compact, and name the action accessibly.

```jsx
import EditIcon from '@mui/icons-material/Edit';
import IconButton from '@mui/material/IconButton';

<IconButton aria-label="Edit profile" onClick={onEdit}>
  <EditIcon />
</IconButton>
```

For an icon plus visible label, prefer `Button` with `startIcon`:

```jsx
<Button startIcon={<EditIcon aria-hidden="true" />}>Edit profile</Button>
```

## Button groups

`ButtonGroup` visually groups related actions. Keep the group short and do not use it to imply that one action is a form field.

```jsx
import ButtonGroup from '@mui/material/ButtonGroup';

<ButtonGroup variant="outlined" aria-label="Text formatting">
  <Button>Bold</Button>
  <Button>Italic</Button>
</ButtonGroup>
```

For a mutually exclusive choice, use `ToggleButtonGroup` instead; ensure selected state is visible and the controls have an accessible label.

## Floating action button

A `Fab` emphasizes a frequent primary action, often on a mobile screen. Give it a label, especially when it contains only an icon.

```jsx
import AddIcon from '@mui/icons-material/Add';
import Fab from '@mui/material/Fab';

<Fab color="primary" aria-label="Add task" onClick={addTask}>
  <AddIcon />
</Fab>
```

Do not place a floating action button where it covers important content or keyboard focus.

## Confirmation before destructive actions

A destructive action may require a confirmation dialog or undo option. Do not rely only on a red button; explain the consequence, and ensure the operation can be canceled where appropriate. The dialog chapter covers the full pattern.

## Exercises

1. Choose button or link for “Open settings” and for “Delete account”.
2. Add a disabled button while a form is invalid.
3. Create an icon-only edit button with an accessible name.
4. Put submit and reset actions in a form with explicit types.

### Answers

1. “Open settings” navigates, so use a link. “Delete account” changes data, so use a button and usually confirm the destructive action.
2. Render `<Button disabled={!isValid}>Continue</Button>` and make sure the reason for disabled state is explained nearby if it is not obvious.
3. Use `<IconButton aria-label="Edit account"><EditIcon /></IconButton>`.
4. Use `<Button type="submit">Save</Button>` and `<Button type="button" onClick={reset}>Reset</Button>` inside the form.

## Challenge: save and cancel toolbar

Create a responsive toolbar with a heading, a save action, and a cancel action. Save is primary; cancel is an action button that does not submit a form. On narrow screens stack the controls.

### One possible solution

```jsx
import Button from '@mui/material/Button';
import Stack from '@mui/material/Stack';
import Typography from '@mui/material/Typography';

function EditToolbar({ onSave, onCancel }) {
  return (
    <Stack
      direction={{ xs: 'column', sm: 'row' }}
      spacing={1}
      alignItems={{ xs: 'stretch', sm: 'center' }}
    >
      <Typography component="h1" variant="h5" sx={{ flexGrow: 1 }}>
        Edit profile
      </Typography>
      <Button type="button" onClick={onCancel}>Cancel</Button>
      <Button type="button" variant="contained" onClick={onSave}>Save</Button>
    </Stack>
  );
}
```

## Key points

- Buttons perform actions; links navigate.
- Use visual hierarchy to identify the main action.
- Give icon-only buttons a clear accessible name.
- Set form button types explicitly.
- Confirm destructive actions and avoid covering content with floating controls.

## References

- [Button](https://mui.com/material-ui/react-button/)
- [Icon Button](https://mui.com/material-ui/react-icon-button/)
- [Button Group](https://mui.com/material-ui/react-button-group/)
- [Floating Action Button](https://mui.com/material-ui/react-floating-action-button/)
