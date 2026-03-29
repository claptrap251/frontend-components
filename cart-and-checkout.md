# Cart & Checkout Patterns

## Shopping Cart

### Mini Cart (Drawer)
- Slides in from right on "Add to Cart" action
- Shows: item thumbnail, name, quantity, price, running total
- "View Cart" and "Checkout" CTAs
- Auto-closes after 5 seconds
- Accessible: focus trapped while open, ESC to close

### Full Cart Page
- Item list with quantity adjusters, remove buttons, "Save for Later"
- Order summary sidebar: subtotal, estimated shipping, tax, promo code, total
- "Proceed to Checkout" primary CTA
- Cart persistence: 30 days via server-side storage
- Low stock warnings on items
- Free shipping progress bar ("$12 away from free shipping!")

### Empty Cart State
- Friendly illustration
- "Continue Shopping" CTA
- Recently viewed products carousel
- Popular products section

## Checkout Flow

### Step 1: Shipping Address
- Saved addresses with default selection
- "Add new address" with autocomplete (Google Places)
- Gift order toggle (hides prices on packing slip)

### Step 2: Shipping Method
- Standard (5-7 days): Free over $50
- Express (2-3 days): $9.99
- Next Day: $19.99
- Store Pickup: Free
- Show estimated delivery dates per option

### Step 3: Payment
- Saved cards with default
- New card via Stripe Elements
- PayPal, Apple Pay, Google Pay
- Buy Now Pay Later (Klarna/Affirm)
- Gift card / store credit redemption

### Step 4: Review & Place Order
- Full order summary
- Edit links for each section
- Terms acceptance checkbox
- "Place Order" CTA with loading state
- Stock re-validated before final submission

### Order Confirmation
- Order number and confirmation email sent
- Estimated delivery date
- "Continue Shopping" link
- Cross-sell recommendations ("Customers also bought")
