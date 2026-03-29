# Product Display Patterns

## Product Listing Page (PLP)

### Grid Layout
- Desktop: 3-4 columns, depending on sidebar presence
- Tablet: 2 columns
- Mobile: 1 column (full width cards) or 2 columns (compact)
- Toggle between grid and list views, persisted in user preferences

### Product Card Anatomy
- **Image**: Lazy loaded, WebP with JPEG fallback, 1:1 aspect ratio
- **Title**: 2 lines max, truncated with ellipsis
- **Price**: Current price prominent, original price struck through if on sale
- **Rating**: Star display (1-5) with review count
- **Quick Actions**: "Add to Cart" button, wishlist heart icon
- **Variant Swatches**: Show up to 4 color options, "+N more" for rest

### Filtering
- Sidebar filters on desktop, bottom sheet on mobile
- Filter types: category tree, price range slider, multi-select (brand, size, color), toggle (in-stock, on-sale)
- Show active filter count on mobile filter button
- "Clear all" link when any filters active

### Sorting
- Options: Relevance (default), Price low-high, Price high-low, Newest, Best selling, Top rated
- Persist sort preference per category

### Pagination
- Infinite scroll with "Load More" button fallback
- 24 products per page
- URL updates with page number for shareability and SEO
- "Back to top" floating button after 2 pages scrolled
