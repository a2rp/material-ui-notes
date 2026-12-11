# 20 — Localization and right-to-left layouts

Localization adapts the interface for a language and region. It includes translated text, dates, numbers, plural forms, and layout direction. MUI can localize some built-in component labels; your application still owns its content and translation workflow.

## Set built-in component locale text

```jsx
import { createTheme, ThemeProvider } from '@mui/material/styles';
import { deDE } from '@mui/material/locale';

const theme = createTheme(
  { palette: { primary: { main: '#2457c5' } } },
  deDE,
);

function App() {
  return <ThemeProvider theme={theme}><Pages /></ThemeProvider>;
}
```

The locale object changes supported MUI component text. It does not translate your own buttons, help text, or server messages. Use an application internationalization library or translation layer for product copy.

MUI X components such as Data Grid and pickers have their own localization configuration. Follow each package's guide; changing the Material UI locale does not automatically localize every separate package.

## Format dates and numbers

Use locale-aware formatting rather than hard-coded separators:

```js
const amount = new Intl.NumberFormat('de-DE', {
  style: 'currency',
  currency: 'EUR',
}).format(1234.5);
// Example display: 1.234,50 €
```

Date and time formatting also depends on locale and timezone. Store data in a well-defined form and format it for the user at display time.

## Right-to-left support

Languages such as Arabic and Hebrew are written right-to-left. A full RTL setup has three parts: document direction, MUI theme direction, and style transformation for Emotion.

```bash
npm install stylis @mui/stylis-plugin-rtl
```

```jsx
import { CacheProvider } from '@emotion/react';
import createCache from '@emotion/cache';
import { prefixer } from 'stylis';
import rtlPlugin from '@mui/stylis-plugin-rtl';
import { createTheme, ThemeProvider } from '@mui/material/styles';

const rtlCache = createCache({
  key: 'muirtl',
  stylisPlugins: [prefixer, rtlPlugin],
});
const rtlTheme = createTheme({ direction: 'rtl' });

function RtlApp() {
  return (
    <CacheProvider value={rtlCache}>
      <ThemeProvider theme={rtlTheme}>
        <div dir="rtl"><Pages /></div>
      </ThemeProvider>
    </CacheProvider>
  );
}
```

Set `dir="rtl"` on the document root for a whole RTL app. For a local RTL region, set direction locally. Components rendered through portals, such as dialogs, are outside the local DOM subtree; set direction on the component or configure direction globally.

## Use logical CSS properties

Prefer `marginInlineStart` and `paddingInlineEnd` over `marginLeft` and `paddingRight` when the layout should mirror naturally. MUI's RTL plugin can flip many directional styles; logical properties express intent directly and reduce direction-specific overrides.

```jsx
<Box sx={{ paddingInline: 2, marginInlineStart: 1 }}>
  Direction-aware spacing
</Box>
```

Review icons and content too: arrows, progress flow, punctuation, mixed-language text, and phone numbers may need special handling. Do not mirror icons that have a universal orientation, such as a play symbol, without checking their meaning.

## Exercises

1. Configure German locale text in the theme.
2. Format an amount for the Japanese yen locale.
3. Name the three parts needed for a full RTL Emotion setup.
4. Why might a dialog ignore a locally set `dir="rtl"` on its parent?

### Answers

1. Import `deDE` from `@mui/material/locale` and pass it as the second argument to `createTheme`.
2. Use `new Intl.NumberFormat('ja-JP', { style: 'currency', currency: 'JPY' }).format(value)`.
3. Set HTML direction, set `theme.direction`, and provide an Emotion cache with the RTL style plugin.
4. A dialog uses a portal and renders outside its parent's DOM subtree; apply direction globally or directly to the dialog.

## Challenge: locale-aware settings panel

Build a settings panel with a locale-specific currency value, translated component labels, and a direction switch. Document which strings come from MUI and which come from your translation system. Test a dialog in both LTR and RTL.

### One possible solution outline

Use a locale object in `createTheme`, an application translation function for your own strings, and `Intl.NumberFormat` for currency. For RTL, use a matching theme, `dir="rtl"`, and Emotion RTL cache. Open the dialog and inspect its direction because portal content may need direction explicitly.

## Key points

- Component locale text and application copy are separate concerns.
- Format numbers and dates with locale-aware tools.
- RTL requires document direction, theme direction, and style transformation.
- Test portal components and mixed-direction content.

## References

- [Localization](https://mui.com/material-ui/guides/localization/)
- [Right-to-left support](https://mui.com/material-ui/customization/right-to-left/)
- [MUI X Data Grid localization](https://mui.com/x/react-data-grid/localization/)
