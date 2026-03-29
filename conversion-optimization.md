# Conversion Optimization Patterns

## Product Detail Page Optimization

- Large, zoomable images (pinch on mobile, hover on desktop)
- Price prominently displayed above the fold
- "Add to Cart" button always visible (sticky on mobile)
- Social proof: review count, "X people bought today"
- Urgency signals: low stock warning, sale countdown timer
- Trust signals: free returns badge, secure checkout icon

## Checkout Optimization

- Guest checkout option (don't force account creation)
- Progress indicator showing current step
- Auto-fill from browser/OS where possible
- Real-time validation on each field (no submit-then-fix)
- Remember payment method for returning customers
- Express checkout buttons above the fold (Apple Pay, Google Pay)

## Abandoned Cart Recovery

- Email sequence: 1 hour, 24 hours, 72 hours after abandonment
- Include cart items with images and prices
- Personalized subject lines
- Optional: 10% discount in the 72-hour email
- Deep link back to cart with items preserved

## Analytics Events to Track

- Product viewed (PDP)
- Added to cart (with source: PLP quick-add vs PDP)
- Cart viewed
- Checkout started
- Each checkout step completed
- Order placed (with revenue, items, shipping method)
- Wishlist added/removed
- Search performed (with query and result count)

## A/B Testing Framework

- Feature flags for variant assignment
- Consistent assignment per user (cookie-based)
- Minimum 2 weeks runtime per test
- Statistical significance threshold: 95%
- Primary metric per test (don't optimize for everything)
