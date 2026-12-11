# 24 — Testing Material UI components

Test what users can observe and do. Avoid tying tests to MUI's internal React tree or generated CSS classes; those details can change without changing the user experience.

## Install a testing library

A common setup is React Testing Library with `user-event`. Add a test runner such as Vitest or Jest according to your project.

```bash
npm install -D @testing-library/react @testing-library/user-event @testing-library/jest-dom
```

The exact runner configuration depends on your starter. Configure a DOM environment and load `jest-dom` matchers in the setup file if you want to use matchers such as `toBeInTheDocument()`.

## Test a user action

Component:

```jsx
import * as React from 'react';
import Button from '@mui/material/Button';
import Typography from '@mui/material/Typography';

export function SaveStatus() {
  const [saved, setSaved] = React.useState(false);
  return (
    <>
      <Button onClick={() => setSaved(true)}>Save changes</Button>
      {saved && <Typography role="status">Changes saved</Typography>}
    </>
  );
}
```

Vitest test:

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';
import { SaveStatus } from './SaveStatus';

describe('SaveStatus', () => {
  it('shows confirmation after the user saves', async () => {
    const user = userEvent.setup();
    render(<SaveStatus />);

    await user.click(screen.getByRole('button', { name: 'Save changes' }));

    expect(screen.getByRole('status').textContent).toBe('Changes saved');
  });
});
```

This test queries by role and accessible name, then interacts as a user would. It does not ask whether a specific MUI component is inside the tree.

## Test fields by label

```jsx
render(<TextField label="Email address" />);
expect(screen.getByRole('textbox', { name: 'Email address' })).toBeTruthy();
```

If a test cannot find a field by its label, that may reveal an accessibility issue in the UI.

## Test async states

For an async action, test the loading, success, and error experience. Use `findByRole` or `waitFor` for asynchronous DOM changes. Avoid arbitrary timeouts; wait for the state the user should see.

## Theme and provider wrappers

If a component depends on a theme or router, create a reusable test `render` helper that wraps it with the required providers. Keep the helper close to the test setup and do not silently provide production-only behavior that the component needs to work.

## What not to test

- Do not assert MUI's generated CSS class hash.
- Avoid snapshots as the only test of behavior.
- Do not test private implementation details such as hook call counts.
- Do test visible labels, outcomes, keyboard behavior, and error messages.

## Exercises

1. Find a button by role and accessible name.
2. Find a text field by its label.
3. Why are generated CSS class assertions brittle?
4. How should a test wait for async success?

### Answers

1. `screen.getByRole('button', { name: 'Save changes' })`.
2. `screen.getByRole('textbox', { name: 'Email address' })` or `getByLabelText('Email address')`.
3. Generated classes are implementation details and may change while the visible behavior remains correct.
4. Use `findByRole` or `waitFor` to await the expected DOM state rather than sleeping for a fixed number of milliseconds.

## Challenge: test a validated form

Write tests for a form with an email field and Save button. Verify that an invalid email shows an error and valid input shows success. Query by label, role, and visible text.

### One possible solution outline

Render the form. Type an invalid address with `user.type`, submit, then assert the accessible error text appears. Clear and type a valid address, submit, and await the success status with `findByRole('status')`. The exact input and matcher setup depends on the form and test runner.

## Key points

- Test user-visible behavior through roles and labels.
- Use user-event for realistic input.
- Await async UI states instead of fixed delays.
- Avoid generated classes and implementation-only assertions.

## References

- [Material UI testing guide](https://mui.com/material-ui/guides/testing/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [user-event](https://testing-library.com/docs/user-event/intro/)
