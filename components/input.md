# Input Field Component

## Overview

Text input for forms. Follows design system spacing and typography tokens. Supports labels, help text, error states, and icons.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `label` | `string` | — | Field label (required for accessibility) |
| `placeholder` | `string` | — | Placeholder text |
| `error` | `string` | — | Error message (triggers error state) |
| `helpText` | `string` | — | Helper text below input |
| `size` | `sm \| md \| lg` | `md` | Input size |
| `disabled` | `boolean` | `false` | Disables input |
| `leadingIcon` | `ReactNode` | — | Icon inside input (left) |

## Anatomy

```
┌─ Label ──────────────────────┐
│ [icon] Placeholder text      │  ← Input field
└──────────────────────────────┘
  Help text or error message       ← Below field
```

## Sizing

| Size | Height | Font | Padding |
|------|--------|------|---------|
| `sm` | 32px | `body-sm` | `space-2` × `space-3` |
| `md` | 40px | `body-lg` | `space-2` × `space-3` |
| `lg` | 48px | `body-lg` | `space-3` × `space-4` |

## States

- **Default**: Gray 300 border, white background
- **Focus**: Blue 500 border, light blue ring
- **Error**: Error red border, error icon, error message in red
- **Disabled**: Gray 100 background, 50% opacity

## Accessibility

- Label associated via `htmlFor`/`id`
- Error messages linked with `aria-describedby`
- Required fields use `aria-required="true"`
- Error state uses `aria-invalid="true"`
