# 18 — Date and time pickers

Date and time pickers are optional MUI X components. Use them when people need to select dates or times with a calendar-like interaction. For simple values, a native date input may be enough.

## Install a picker and date adapter

MUI X Pickers use a date library adapter. This example uses Day.js:

```bash
npm install @mui/x-date-pickers dayjs @mui/material @emotion/react @emotion/styled
```

Packages and adapter support can change, so check the official install guide for your versions.

## Provide a LocalizationProvider

The provider shares a date adapter with pickers below it.

```jsx
import { LocalizationProvider } from '@mui/x-date-pickers/LocalizationProvider';
import { AdapterDayjs } from '@mui/x-date-pickers/AdapterDayjs';
import { DatePicker } from '@mui/x-date-pickers/DatePicker';

function App() {
  return (
    <LocalizationProvider dateAdapter={AdapterDayjs}>
      <BookingForm />
    </LocalizationProvider>
  );
}
```

The adapter translates between the picker and the chosen date library. Keep the value type consistent with the adapter; Day.js examples use Day.js objects or `null`.

## Controlled DatePicker

```jsx
import * as React from 'react';
import dayjs from 'dayjs';
import { DatePicker } from '@mui/x-date-pickers/DatePicker';

function BookingDate() {
  const [date, setDate] = React.useState(dayjs());

  return (
    <DatePicker
      label="Booking date"
      value={date}
      onChange={(newDate) => setDate(newDate)}
      disablePast
      slotProps={{ textField: { helperText: 'Choose today or a future date.' } }}
    />
  );
}
```

The picker may produce an invalid or empty value during editing. Validate before saving, and do not call `format()` on a null or invalid value.

## Date and time together

Use `DateTimePicker` when both parts of a timestamp matter:

```jsx
import { DateTimePicker } from '@mui/x-date-pickers/DateTimePicker';

<DateTimePicker
  label="Meeting time"
  value={meetingTime}
  onChange={setMeetingTime}
  slotProps={{ textField: { fullWidth: true } }}
/>
```

Think about time zones. A local wall-clock value such as “9:00 AM” is not the same as a globally unique timestamp. Decide whether the product stores local time with a zone, a UTC timestamp, or a date-only value.

## Validation

Use `minDate`, `maxDate`, `disablePast`, and validation props to guide selection, then validate again in the submit handler and on the server.

```jsx
<DatePicker
  label="Appointment date"
  value={date}
  onChange={setDate}
  minDate={dayjs()}
  slotProps={{ textField: { helperText: 'Appointments must be today or later.' } }}
/>
```

## Localization

The date adapter handles parsing and formatting rules. Configure locale according to the official guide, and ensure labels, button text, and validation messages are localized too. A localized date format alone does not localize the whole form.

## Exercises

1. Install a date picker and its adapter, then wrap the form in `LocalizationProvider`.
2. Store a selected date in React state and show its formatted value only if valid.
3. Which is appropriate for a birthday: `DatePicker` or `DateTimePicker`? Why?
4. Why should a date still be validated on submit?

### Answers

1. Install `@mui/x-date-pickers` and the chosen date library, import its adapter, and wrap the picker in `LocalizationProvider`.
2. Use a controlled `DatePicker`; check `date && date.isValid()` before `date.format('YYYY-MM-DD')` with Day.js.
3. A birthday is usually a calendar date without a time, so a `DatePicker` is usually the better model.
4. UI restrictions can be bypassed; submitted data must be validated before it is stored or used.

## Challenge: appointment form

Build a form with a customer name and future appointment date/time. Show a clear error if a required value is missing, and only display a confirmation after submit validation succeeds. Decide and document the time-zone policy.

### One possible solution outline

Use `TextField` for the name and `DateTimePicker` for appointment time inside a `LocalizationProvider`. On submit, verify the trimmed name and that the date object exists, is valid, and is not before the allowed minimum. Show an `Alert` on success. In the product documentation, say whether the chosen time is stored in UTC or with a named timezone; do not silently reinterpret it.

## Key points

- Pickers are separate MUI X packages and require an adapter.
- Use a consistent value type for the chosen adapter.
- Validate null, invalid, and out-of-range values before saving.
- Decide how time zones and locale should behave.

## References

- [Date and Time Pickers](https://mui.com/x/react-date-pickers/)
- [Quickstart](https://mui.com/x/react-date-pickers/quickstart/)
- [Localization](https://mui.com/x/react-date-pickers/adapters-locale/)
