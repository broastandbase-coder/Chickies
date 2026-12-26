# CHICKIES architecture and design system

## Architecture
- React + TypeScript + Vite frontend using Wouter routes.
- Express/tRPC/Drizzle backend remains available for real order/content APIs.
- Managed MySQL selected at project initialization; schema can grow from the starter users table.
- Supplied logo lives at `public/assets/chickies-logo.png` and is used unchanged in the first build.
- Route metadata is declared in `public/manus-routes.json`; `/admin` remains intentionally excluded.

## Design movement
Flame & Cream editorial fast-food design: a warm, illustrated, campaign-ready system that combines bold food merchandising with calm cream space and tactile paper-like layering.

## Core principles
1. Make food and ordering immediately discoverable.
2. Use the logo's illustrated energy without turning every section into a loud promo.
3. Connect sections through angled cutaways, overlapping imagery, and repeated rhythm.
4. Make fulfillment, value, and product choices obvious before checkout.

## Color philosophy
Cream is the canvas and breathing room; flame orange is the ownable signature color; deep red adds appetite and depth; charcoal carries clarity; golden yellow provides seasoning-like sparks. WhatsApp green is reserved for contact/order handoff.

## Layout paradigm
Editorial bands with offset columns, diagonal transitions, framed imagery, and asymmetric hero compositions. Cards are used for products and actions, not as the entire page structure.

## Signature elements
- Orange flame rule and red/orange edge framing around key sections.
- Cream paper field with subtle radial grain-like gradients made in CSS.
- Logo-led mascot moments and pill active states that glide across navigation.

## Interaction and animation
- Active nav pill transitions with a 180ms ease-out movement.
- Product cards float subtly on hover; cart confirmation uses a short 0.8s scale/translate state.
- Respect `prefers-reduced-motion`; disable transforms and looping movement when requested.
- Keep buttons readable and stateful rather than relying on icon-only feedback.

## Typography
- Luckiest Guy for display headings and campaign moments.
- Space Grotesk for subheads, product text and body copy.
- Libre Baskerville for button labels, giving calls to action a food-poster feel.
- Oswald for navigation, metadata and footer labels.

## Brand essence
A cheeky, craveable chicken stop for fast meals and easy group ordering. Personality: playful, generous, energetic.

## Brand voice
Short, confident, appetite-led copy. Examples: “Crispy starts here.” and “Pick your crunch, we’ll handle the rest.”

## Signature brand color
Flame orange `#F4511E`.
