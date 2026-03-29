# Wishlist & Saved Items Patterns

## Adding to Wishlist

- Heart icon on product cards (PLP) — toggles add/remove
- "Add to Wishlist" button on product detail page (PDP)
- "Save for Later" in shopping cart moves item to default wishlist
- Requires authentication — prompt login/register if guest

## Wishlist Page

- Grid layout matching PLP product card style
- Each item shows: current price, stock status, "Add to Cart" button
- Bulk actions: "Add All to Cart", "Remove Selected"
- Sort by: Date added (default), Price, Name
- Share wishlist via unique link

## Price Tracking

- Track price changes on wishlisted items
- Email notification on price drop
- Show price history sparkline on wishlist cards
- "Sale" badge when item goes on sale

## Back in Stock Notifications

- "Notify Me" button on out-of-stock PDP
- Email + push notification when item returns
- Auto-remove notification after 30 days or after purchase

## Multiple Lists

- Default "My Wishlist" created for all users
- Create custom lists: "Birthday", "Home Office", "Gift Ideas"
- Move items between lists via dropdown
- Set visibility: Private (default), Shared (link), Public (profile)

## Guest Wishlist

- Store in localStorage for unauthenticated users
- Merge with account wishlist on login/registration
- Show "Create account to save your wishlist" prompt after 3 items
