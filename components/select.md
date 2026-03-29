# Select Dropdown Component

## Overview

Dropdown select for choosing from a list of options. Built on the design system's form patterns with consistent sizing, color tokens, and keyboard navigation.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `label` | `string` | — | Field label |
| `options` | `{ value: string; label: string }[]` | `[]` | Options list |
| `value` | `string` | — | Selected value |
| `onChange` | `(value: string) => void` | — | Change handler |
| `placeholder` | `string` | `"Select..."` | Placeholder when empty |
| `error` | `string` | — | Error message |
| `size` | `sm \| md \| lg` | `md` | Component size |
| `searchable` | `boolean` | `false` | Enables type-to-search |

## Keyboard Navigation

- `Space` / `Enter` — Open dropdown, select focused option
- `ArrowUp` / `ArrowDown` — Navigate options
- `Home` / `End` — Jump to first/last option
- `Escape` — Close dropdown
- Type characters — Jump to matching option

## Accessibility

- Uses `role="listbox"` for the dropdown
- Options use `role="option"` with `aria-selected`
- Trigger uses `aria-haspopup="listbox"` and `aria-expanded`
- Focus management: focus moves into dropdown on open, returns to trigger on close
