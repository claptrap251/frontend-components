# Modal Component

## Overview

Overlay dialog for focused tasks. Manages focus trapping, scroll locking, and accessible dismiss patterns. Uses design system spacing for padding and typography tokens for content.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `open` | `boolean` | `false` | Controls visibility |
| `onClose` | `() => void` | — | Close handler |
| `title` | `string` | — | Header title |
| `size` | `sm \| md \| lg \| full` | `md` | Modal width |
| `closable` | `boolean` | `true` | Shows close button |

## Sizes

| Size | Max Width |
|------|-----------|
| `sm` | 400px |
| `md` | 560px |
| `lg` | 720px |
| `full` | 100vw - 48px |

## Behavior

- **Backdrop**: Semi-transparent overlay, click to close (if `closable`)
- **Animation**: Fade in + slide up (150ms ease-out)
- **Scroll**: Body scroll locked while open, modal content scrolls independently
- **Stacking**: Multiple modals stack with incrementing z-index

## Focus Management

- On open: focus moves to first focusable element inside modal
- Focus is trapped — Tab cycles within modal only
- On close: focus returns to the element that opened the modal
- Escape key closes the modal

## Accessibility

- Uses `role="dialog"` with `aria-modal="true"`
- `aria-labelledby` points to the title element
- Backdrop uses `aria-hidden="true"`
- Close button has `aria-label="Close"`
