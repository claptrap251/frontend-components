# Data Table Component

## Overview

Displays tabular data with sorting, pagination, and row selection. Built on design system typography and spacing tokens. Supports responsive behavior for mobile viewports.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `columns` | `Column[]` | — | Column definitions |
| `data` | `Row[]` | — | Row data |
| `sortable` | `boolean` | `false` | Enable column sorting |
| `selectable` | `boolean` | `false` | Enable row checkboxes |
| `pagination` | `boolean \| { pageSize: number }` | `false` | Enable pagination |
| `emptyMessage` | `string` | `"No data"` | Empty state message |
| `loading` | `boolean` | `false` | Shows skeleton rows |

## Column Definition

```typescript
interface Column {
  key: string;
  header: string;
  sortable?: boolean;
  width?: string;
  align?: "left" | "center" | "right";
  render?: (value: any, row: Row) => ReactNode;
}
```

## Sorting

- Click column header to sort ascending
- Click again for descending
- Click again to clear sort
- Visual indicator: arrow icon in header
- Only one column sorted at a time

## Pagination

- Default page size: 10 rows
- Shows: "Showing 1-10 of 42 results"
- Previous / Next buttons
- Page number display

## Responsive

- Below 768px: horizontal scroll with sticky first column
- Touch-friendly row spacing (minimum 48px row height)

## Accessibility

- Uses proper `<table>`, `<thead>`, `<tbody>` elements
- Sortable headers use `aria-sort` attribute
- Selectable rows use checkbox inputs with labels
- Pagination controls are keyboard accessible
- Loading state announced via `aria-busy`
