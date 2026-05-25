## What I picked

Cart drawer shows "Calculated at checkout" on the delivery row at exactly the free shipping threshold ($100), while the progress bar right above it says "Free Delivery Unlocked!" at the same time.

## Why it's the highest-impact thing here

Customer hits $100, sees the bar say free shipping is unlocked, then sees the delivery row say they still owe shipping. Most will remove an item or bail, not assume the bar is right. Its a one char fix with no risk of breaking anything else, so the return on fixing it is as high as it gets.

Hits worse on mobile since both elements are right next to each other.

## What I did

Found the delivery charges block in `snippets/cart-drawer.liquid`. The progress bar uses implicit `>=` (Stage 1 ends at `total < shipping_value`, so Stage 2 kicks in at exactly the threshold). The delivery row used strict `>` instead of `>=` for both tiers, so at exactly $100 or $250 neither "Free" label fires.

Fixed both comparisons:
- `total_price_for_shipping > settings.shipping_value` to `>=`
- `total_price_for_shipping > settings.express_value` to `>=`

## What I'd do next

- Write a test that sets cart total to exactly the threshold and checks the delivery label matches the progress bar, so this cant regress silently.
- Check the same boundary logic in the announcement bar and the PDP delivery estimate snippet.
- Show the free shipping threshold on the product page so customers know before they even open the cart.
