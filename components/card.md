# Card Component

## Overview

Content container with consistent padding, border radius, and shadow. Uses design system spacing tokens and supports light/dark mode via color tokens.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `default \| outlined \| elevated` | `default` | Visual style |
| `padding` | `sm \| md \| lg` | `md` | Internal padding |
| `clickable` | `boolean` | `false` | Adds hover effect and cursor |
| `selected` | `boolean` | `false` | Selected highlight state |

## Variants

| Variant | Background | Border | Shadow |
|---------|-----------|--------|--------|
| `default` | White / Gray 800 | Gray 200 / Gray 700 | none |
| `outlined` | transparent | Gray 300 / Gray 600 | none |
| `elevated` | White / Gray 800 | none | `shadow-md` |

## Padding

| Size | Padding |
|------|---------|
| `sm` | `space-3` (12px) |
| `md` | `space-4` (16px) |
| `lg` | `space-6` (24px) |

## Clickable State

When `clickable` is true:
- Cursor changes to pointer
- Hover: subtle background shift
- Active: slight scale transform (0.98)
- Focus: visible focus ring (keyboard navigation)
- Announces as button to screen readers
