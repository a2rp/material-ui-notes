# 19 — Accessibility and keyboard navigation

Accessibility means people with different abilities can understand and use the interface. A component library can provide useful defaults, but it cannot decide whether your labels, page structure, color contrast, and interaction make sense.

## Use semantic HTML

Choose elements for their purpose: headings for headings, buttons for actions, anchors for navigation, labels for fields, and lists for collections. MUI components often support `component` so you can keep their styling while choosing semantic markup.

```jsx
<Typography variant="h4" component="h1">Account settings</Typography>
<Button type="button" onClick={save}>Save changes</Button>
<Link href="/help">Read help</Link>
```

Do not style a `div` to look like a button when a real `Button` is available. Native semantics include expected keyboard behavior.

## Label every field

```jsx
<TextField
  label="Email address"
  type="email"
  required
  helperText="Used only for account notices."
/>
```

Icon-only controls need accessible names:

```jsx
<IconButton aria-label="Close dialog" onClick={onClose}>
  <CloseIcon />
</IconButton>
```

The accessible name should describe the action, not the icon's shape.

## Keyboard access and focus

Use `Tab` and `Shift+Tab` to move between controls, `Enter` or `Space` to activate buttons, and arrow keys where a widget's pattern expects them. Test the whole page without a mouse. Keep a visible focus indicator; do not use `outline: none` unless you replace it with an equally visible style.

Dialogs and menus should manage focus while open and return it after close. MUI provides behavior for common components, but test your actual composition, especially custom slots and nested controls.

## Color and contrast

Use readable text/background contrast. Do not communicate meaning only with color: add text, iconography, or another signal. Check both light and dark themes, disabled text, error messages, focus rings, and hover states.

```jsx
<Alert severity="error">Could not save. Check your connection and try again.</Alert>
```

This message explains the problem and a possible next step; a red background alone would not.

## Headings and landmarks

Keep a logical heading sequence and provide page landmarks such as `header`, `nav`, and `main`. A heading should describe the section that follows. A skip link helps keyboard users bypass repeated navigation.

## Motion and interaction

Avoid unnecessary animation. If an animation is important, respect reduced-motion preferences and avoid flashing or rapidly moving content. Provide an undo or confirmation for destructive actions where appropriate. Ensure controls are large enough to tap and not too close together.

## Automated checks are not enough

Lint and accessibility scanners can catch some problems, but they cannot decide whether instructions are understandable or whether a workflow is practical. Combine automated checks with keyboard testing, zoom, screen-reader checks, and feedback from users.

## Exercises

1. Improve a text field that uses only placeholder text by adding a label.
2. Add a name to an icon-only close button.
3. Describe how to test a dialog without a mouse.
4. Replace a red-only error indicator with an accessible message.

### Answers

1. Use `label="Email address"`; keep placeholder text only as an optional example, not the sole label.
2. Use `aria-label="Close dialog"` on the `IconButton`.
3. Tab to the trigger, activate it, verify focus moves into the dialog, navigate its controls, close with Escape when permitted, and confirm focus returns to the trigger.
4. Render an `Alert` with text such as “Could not save. Check the required fields and try again.”

## Challenge: accessible form review

Build a small form with a name, email, Save button, and error state. Then make a checklist and test labels, required-field communication, keyboard focus, visible error text, and status after submit.

### One possible solution outline

Use labeled `TextField`s with `required`, connect validation messages using the component's helper/error props, and render an `Alert` after a failed submission. Keep the Save button a real `Button` with `type="submit"`. Tab through every control, zoom to 200%, and verify focus and content remain visible.

## Key points

- Use native semantics and clear accessible names.
- Test with keyboard, zoom, and assistive technology.
- Keep focus visible and status understandable without color alone.
- Treat accessibility as part of design and testing, not a finishing patch.

## References

- [Material UI accessibility](https://mui.com/material-ui/guides/accessibility/)
- [Accessibility conformance reports](https://mui.com/material-ui/getting-started/accessibility/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
