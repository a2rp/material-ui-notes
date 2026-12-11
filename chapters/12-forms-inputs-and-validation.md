# 12 — Forms, inputs, and validation

Forms collect information. Good form design explains what is needed, labels each field, shows useful errors, and lets keyboard and assistive-technology users complete the same tasks.

## TextField basics

`TextField` combines a label, input, and helper text for common fields.

```jsx
import TextField from '@mui/material/TextField';

<TextField
  label="Email address"
  type="email"
  helperText="We will send a confirmation link."
  fullWidth
/>
```

Use the correct input type where it helps the browser. Do not use placeholder text as the only label: it disappears when a value is entered.

## Controlled fields and error messages

Keep the value in React state when you need validation, conditional UI, or submit handling.

```jsx
import * as React from 'react';
import TextField from '@mui/material/TextField';

function EmailField() {
  const [email, setEmail] = React.useState('');
  const hasValue = email.length > 0;
  const looksLikeEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  const hasError = hasValue && !looksLikeEmail;

  return (
    <TextField
      label="Email address"
      type="email"
      value={email}
      onChange={(event) => setEmail(event.target.value)}
      error={hasError}
      helperText={hasError ? 'Enter an email such as name@example.com.' : ' '}
      fullWidth
    />
  );
}
```

This simple check is only a usability hint; server-side validation is still required. Keep helper text space stable with a single space when the field has no message.

## A complete form

```jsx
import * as React from 'react';
import Alert from '@mui/material/Alert';
import Button from '@mui/material/Button';
import Stack from '@mui/material/Stack';
import TextField from '@mui/material/TextField';

function ContactForm() {
  const [email, setEmail] = React.useState('');
  const [message, setMessage] = React.useState('');
  const [submitted, setSubmitted] = React.useState(false);
  const emailValid = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);

  function handleSubmit(event) {
    event.preventDefault();
    if (!emailValid || message.trim() === '') return;
    setSubmitted(true);
  }

  return (
    <Stack component="form" spacing={2} onSubmit={handleSubmit} noValidate>
      {submitted && <Alert severity="success">Message ready to send.</Alert>}
      <TextField
        label="Email address"
        type="email"
        required
        value={email}
        onChange={(event) => setEmail(event.target.value)}
        error={email.length > 0 && !emailValid}
        helperText={email.length > 0 && !emailValid ? 'Check the email format.' : ' '}
      />
      <TextField
        label="Message"
        required
        multiline
        minRows={3}
        value={message}
        onChange={(event) => setMessage(event.target.value)}
      />
      <Button type="submit" variant="contained" disabled={!emailValid || !message.trim()}>
        Send message
      </Button>
    </Stack>
  );
}
```

For a real application, connect the submit handler to an API and show loading, success, and failure states. Client validation helps users but does not replace server validation.

## Checkboxes, radio buttons, and switches

Use a checkbox for independent options, radio buttons for one choice in a small set, and a switch for turning a setting on or off. Always pair controls with labels.

```jsx
import Checkbox from '@mui/material/Checkbox';
import FormControlLabel from '@mui/material/FormControlLabel';

<FormControlLabel control={<Checkbox />} label="Email me product updates" />
```

For multiple fields, group them with `FormGroup`, `FormControl`, `FormLabel`, and appropriate helper/error text. See the documented examples for Radio and Switch.

## Select fields

```jsx
import FormControl from '@mui/material/FormControl';
import InputLabel from '@mui/material/InputLabel';
import MenuItem from '@mui/material/MenuItem';
import Select from '@mui/material/Select';

<FormControl fullWidth>
  <InputLabel id="role-label">Role</InputLabel>
  <Select labelId="role-label" id="role" label="Role" value={role} onChange={handleRoleChange}>
    <MenuItem value="designer">Designer</MenuItem>
    <MenuItem value="developer">Developer</MenuItem>
  </Select>
</FormControl>
```

The label ID connects the label to the control. For a long list of choices, consider autocomplete instead of an oversized menu.

## Errors should explain the correction

Use a short error next to the field, explain what is wrong, and say how to fix it. Avoid vague messages such as “Invalid”. Do not announce an error before the user has had a chance to enter a value unless the field is submitted or validation is intentionally immediate.

## Exercises

1. Make a required name field with helper text.
2. Show an email error only after the user starts typing an invalid value.
3. Choose checkbox, radio, or switch for (a) newsletter opt-in, (b) one plan among three, (c) enabling notifications.
4. Why does browser-side validation not remove the need for server validation?

### Answers

1. Use `<TextField label="Name" required helperText="Enter your preferred name." />`.
2. Track the email in state, calculate `hasError`, and pass it to the `error` and `helperText` props as in the example.
3. (a) Checkbox, (b) radio, (c) switch. A checkbox can be toggled independently; radio chooses one option; switch represents an on/off setting.
4. A user can bypass or alter browser code. The server must validate data before trusting or storing it.

## Challenge: profile form

Build a profile form with name, email, role, and an opt-in checkbox. Include labels, helpful errors, and disable Save until required fields are valid. After submit, show a success `Alert`.

### One possible solution outline

Use controlled state for each value. Validate a non-empty trimmed name and a reasonable email pattern. Store role in `Select`; store opt-in in `Checkbox`. In `onSubmit`, call `preventDefault()`, recheck all values, then show the success alert. The contact form above shows the state, validation, and submit shape; add a `FormControl` for role and `FormControlLabel` for opt-in.

## Key points

- Prefer labeled controls; placeholders are not labels.
- Controlled values make validation and submit behavior explicit.
- Errors should state how to correct the field.
- Use the control that matches the decision type.
- Always validate on the server too.

## References

- [Text Field](https://mui.com/material-ui/react-text-field/)
- [Checkbox](https://mui.com/material-ui/react-checkbox/)
- [Radio Group](https://mui.com/material-ui/react-radio-button/)
- [Select](https://mui.com/material-ui/react-select/)
- [Switch](https://mui.com/material-ui/react-switch/)
