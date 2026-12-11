# 17 — Alerts, snackbars, progress, and feedback

An interface should respond to user actions. Tell people when work succeeds, fails, or is still running. Use a persistent inline message for important information and a temporary notification for brief confirmation.

## Alert for a visible message

```jsx
import Alert from '@mui/material/Alert';
import AlertTitle from '@mui/material/AlertTitle';

<Alert severity="success">
  <AlertTitle>Saved</AlertTitle>
  Your profile changes are now available.
</Alert>
```

Other common severities are `info`, `warning`, and `error`. Use concise wording that explains what happened and what the person can do next.

## Snackbar for brief confirmation

```jsx
import * as React from 'react';
import Alert from '@mui/material/Alert';
import Button from '@mui/material/Button';
import Snackbar from '@mui/material/Snackbar';

function SaveAction() {
  const [open, setOpen] = React.useState(false);

  return (
    <>
      <Button onClick={() => setOpen(true)}>Save</Button>
      <Snackbar
        open={open}
        autoHideDuration={4000}
        onClose={(_, reason) => {
          if (reason !== 'clickaway') setOpen(false);
        }}
      >
        <Alert onClose={() => setOpen(false)} severity="success" variant="filled">
          Changes saved
        </Alert>
      </Snackbar>
    </>
  );
}
```

Do not put an essential error in a snackbar that disappears before it can be read. Persistent alerts are better for actionable failures.

## Linear progress

Use `LinearProgress` when an operation has ongoing activity and may have a known percentage.

```jsx
import LinearProgress from '@mui/material/LinearProgress';

<div aria-label="Uploading report">
  <LinearProgress variant="determinate" value={uploadPercent} />
  <span>{uploadPercent}%</span>
</div>
```

Provide a text label and value, because color and movement alone may not communicate progress. The determinate value should be between 0 and 100.

## Circular progress

```jsx
import CircularProgress from '@mui/material/CircularProgress';

<Button disabled={loading}>
  {loading && <CircularProgress size={18} color="inherit" aria-label="Saving" />}
  {loading ? 'Saving…' : 'Save'}
</Button>
```

In production, add spacing and ensure the control has a clear accessible name. Avoid showing a spinner for operations that finish instantly; avoid leaving one spinning forever after a failure.

## Skeleton while content loads

A skeleton previews the shape of content before data arrives. Use it where content will appear and replace it with the real data or an empty/error state.

```jsx
import Skeleton from '@mui/material/Skeleton';

{loading ? <Skeleton variant="rounded" height={120} /> : <ReportCard report={report} />}
```

## Model request states clearly

A data request commonly has `loading`, `error`, `empty`, and `success` states. Make each state visible. Do not represent an error as an empty list.

```jsx
if (loading) return <CircularProgress aria-label="Loading reports" />;
if (error) return <Alert severity="error">Reports could not be loaded. Try again.</Alert>;
if (reports.length === 0) return <Alert severity="info">No reports yet.</Alert>;
return <ReportList reports={reports} />;
```

## Exercises

1. Use an alert for a payment failure and a snackbar for “Copied”. Explain why.
2. Show a progress indicator for an upload with 35% complete.
3. Name the four common request states.
4. Why should a loading state eventually transition to an error state if a request fails?

### Answers

1. Payment failure needs to remain visible and actionable; “Copied” is a brief confirmation that can disappear.
2. Render `<LinearProgress variant="determinate" value={35} />` and include a visible or accessible “35% uploaded” label.
3. Loading, error, empty, and success/populated.
4. Otherwise users may think the app is still working indefinitely and have no recovery action.

## Challenge: save feedback

Create a save button that disables during an async save, shows a loading label, shows a success snackbar on completion, and displays a persistent error alert if saving fails.

### One possible solution outline

Store `loading`, `saved`, and `error` in state. In an `async` handler, set loading, clear old errors, `await saveData()`, then open the snackbar. In `catch`, set an actionable error. In `finally`, clear loading. Render the button disabled while loading, an inline `Alert` for error, and a `Snackbar` for success.

## Key points

- Use persistent alerts for important or actionable messages.
- Use snackbars for brief confirmations.
- Include labels and values for progress indicators.
- Distinguish loading, error, empty, and success states.

## References

- [Alert](https://mui.com/material-ui/react-alert/)
- [Snackbar](https://mui.com/material-ui/react-snackbar/)
- [Progress](https://mui.com/material-ui/react-progress/)
- [Skeleton](https://mui.com/material-ui/react-skeleton/)
