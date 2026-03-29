# Button Component

## Overview

The button component triggers actions. It follows the design system's variant and size patterns, using color tokens from the color palette and typography tokens for text.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `primary \| secondary \| ghost \| danger` | `primary` | Visual style |
| `size` | `sm \| md \| lg` | `md` | Button size |
| `disabled` | `boolean` | `false` | Disables interaction |
| `loading` | `boolean` | `false` | Shows spinner, disables click |
| `icon` | `ReactNode` | — | Leading icon |
| `fullWidth` | `boolean` | `false` | Stretches to container width |

## Sizes

| Size | Height | Font | Padding |
|------|--------|------|---------|
| `sm` | 32px | `body-sm` (14px) | `space-2` × `space-3` |
| `md` | 40px | `body-lg` (16px) | `space-2` × `space-4` |
| `lg` | 48px | `body-lg` (16px) | `space-3` × `space-6` |

## Color Mapping

| Variant | Background | Text | Border |
|---------|-----------|------|--------|
| `primary` | Blue 500 | White | none |
| `secondary` | transparent | Blue 500 | Blue 500 |
| `ghost` | transparent | Gray 700 | none |
| `danger` | Error red | White | none |

## Accessibility

- Uses `<button>` element (never `<div>` or `<a>` for actions)
- `aria-disabled="true"` when disabled (keeps focusability)
- `aria-busy="true"` when loading
- Focus ring: 2px Blue 500 outline with 2px offset
- Minimum touch target: 44x44px (even for `sm` size, via padding)
