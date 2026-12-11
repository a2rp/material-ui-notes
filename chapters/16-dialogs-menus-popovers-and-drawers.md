# 16 — Dialogs, menus, popovers, and drawers

Overlays put temporary content above the page. Use the smallest pattern that fits the task: a menu for a short action list, a dialog for a decision or focused task, a popover for contextual content, and a drawer for navigation or a side panel.

## Dialog with a clear decision

```jsx
import * as React from 'react';
import Button from '@mui/material/Button';
import Dialog from '@mui/material/Dialog';
import DialogActions from '@mui/material/DialogActions';
import DialogContent from '@mui/material/DialogContent';
import DialogContentText from '@mui/material/DialogContentText';
import DialogTitle from '@mui/material/DialogTitle';

function DeleteProjectDialog() {
  const [open, setOpen] = React.useState(false);

  function deleteProject() {
    // Call the API, then close after success.
    setOpen(false);
  }

  return (
    <>
      <Button color="error" onClick={() => setOpen(true)}>Delete project</Button>
      <Dialog open={open} onClose={() => setOpen(false)} aria-labelledby="delete-title">
        <DialogTitle id="delete-title">Delete this project?</DialogTitle>
        <DialogContent>
          <DialogContentText>
            This action removes the project and its settings. You cannot undo it.
          </DialogContentText>
        </DialogContent>
        <DialogActions>
          <Button onClick={() => setOpen(false)}>Cancel</Button>
          <Button color="error" variant="contained" onClick={deleteProject}>
            Delete
          </Button>
        </DialogActions>
      </Dialog>
    </>
  );
}
```

A dialog should have a title, a clear purpose, and a safe way to close. For asynchronous work, disable duplicate submission, show progress, and close only when the operation succeeds or the user explicitly cancels.

## Menu anchored to a button

```jsx
import * as React from 'react';
import Button from '@mui/material/Button';
import Menu from '@mui/material/Menu';
import MenuItem from '@mui/material/MenuItem';

function MoreActions() {
  const [anchorEl, setAnchorEl] = React.useState(null);
  const open = Boolean(anchorEl);

  return (
    <>
      <Button
        aria-controls={open ? 'more-menu' : undefined}
        aria-haspopup="true"
        aria-expanded={open ? 'true' : undefined}
        onClick={(event) => setAnchorEl(event.currentTarget)}
      >
        More actions
      </Button>
      <Menu
        id="more-menu"
        anchorEl={anchorEl}
        open={open}
        onClose={() => setAnchorEl(null)}
      >
        <MenuItem onClick={() => setAnchorEl(null)}>Duplicate</MenuItem>
        <MenuItem onClick={() => setAnchorEl(null)}>Archive</MenuItem>
      </Menu>
    </>
  );
}
```

Close the menu after an action. If an item navigates, render it as a link using your router integration.

## Popover for contextual content

A popover is anchored to an element and can contain more than a simple action list. Use it for contextual detail, not a long workflow that belongs on a page or in a dialog.

```jsx
import * as React from 'react';
import Button from '@mui/material/Button';
import Popover from '@mui/material/Popover';
import Typography from '@mui/material/Typography';

function HelpPopover() {
  const [anchorEl, setAnchorEl] = React.useState(null);
  const open = Boolean(anchorEl);

  return (
    <>
      <Button onClick={(event) => setAnchorEl(event.currentTarget)}>What is this?</Button>
      <Popover
        open={open}
        anchorEl={anchorEl}
        onClose={() => setAnchorEl(null)}
        anchorOrigin={{ vertical: 'bottom', horizontal: 'left' }}
      >
        <Typography sx={{ p: 2, maxWidth: 280 }}>
          This setting controls notifications for this account.
        </Typography>
      </Popover>
    </>
  );
}
```

## Drawers

Drawers are useful for navigation or a panel that needs more room. Use a temporary drawer on mobile and a permanent drawer when desktop navigation should remain visible; see Chapter 15 for the responsive shell pattern.

## Overlay usability checklist

- Put focus into a dialog appropriately and ensure it returns to the trigger when closed.
- Keep Escape and backdrop behavior consistent with the task; do not disable dismissal without a good reason.
- Keep the action order and wording predictable.
- Avoid stacking overlays on top of overlays.
- Test at small viewport sizes and with keyboard only.

MUI's modal-based components implement much of the focus behavior, but custom content and nested interactive elements still need testing.

## Exercises

1. Choose a menu, dialog, or popover for a short “Duplicate / Archive” list.
2. Create a dialog with title, body, Cancel, and Confirm actions.
3. Why should a destructive action explain its consequence?
4. Make a menu button expose its expanded state.

### Answers

1. A menu is appropriate for a short action list anchored to a button.
2. Use `Dialog`, `DialogTitle`, `DialogContent`, `DialogActions`, and a close handler as shown above.
3. The user should understand what will happen before confirming; this reduces accidental loss and supports informed decisions.
4. Set `aria-expanded={open ? 'true' : undefined}` and link `aria-controls` to the menu ID while open.

## Challenge: archive confirmation

Build an “Archive” button that opens a confirmation dialog. Cancel keeps the item; Confirm calls `onArchive` and closes only when the parent reports success. Explain how you would handle a network error.

### One possible solution

Keep `open`, `loading`, and `error` state. On confirm set loading, await `onArchive()`, then close on success. On failure retain the dialog and render an `Alert` describing that archiving failed. Disable both actions while loading and display a progress indicator in the Confirm button. A production implementation should avoid swallowing the error and should let the user retry.

## Key points

- Match the overlay to the job: menu, dialog, popover, or drawer.
- Label dialogs and buttons clearly.
- Manage open state and close after successful actions.
- Preserve focus, keyboard access, and small-screen usability.

## References

- [Dialog](https://mui.com/material-ui/react-dialog/)
- [Menu](https://mui.com/material-ui/react-menu/)
- [Popover](https://mui.com/material-ui/react-popover/)
- [Drawer](https://mui.com/material-ui/react-drawer/)
