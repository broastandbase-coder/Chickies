# CHICKIES product requirements

## Brand and visual direction
- Brand: CHICKIES, a playful fast-food chicken restaurant.
- Use the supplied illustrated chicken logo as the primary brand asset.
- Palette: warm cream, flame orange, deep red, charcoal, golden yellow; WhatsApp green only for WhatsApp actions.
- Fonts: Luckiest Guy headings, Space Grotesk subheadings/body, Libre Baskerville button text, Oswald navigation/footer.
- Visual feel: clean, image-led, food-first, bold, warm, playful, modern; use connected storytelling instead of disconnected rectangles.
- Support subtle/purposeful motion and reduced-motion behavior.

## Public site
- Routes: /, /menu, /deals, /contact, /about, /gallery, /faq, /blog, /reviews, /checkout.
- Fixed desktop glass-style navigation with animated active pill; mobile blurred sidebar/drawer with active pill.
- Homepage: hero, order CTA, deals, trending products, kitchen story, reviews, footer.
- Menu: desktop category navigation, mobile category bar, food cards, sizes/add-ons, add-to-cart feedback, persistent cart.
- Deals: visual deal cards, responsive 3-column desktop / 1-column mobile.
- Contact: illustrated food-themed background, red-orange hero, form, WhatsApp CTA, contact details, map area.
- About, gallery, FAQ, blog and reviews: coherent matching pages with editable-looking content structures.
- Checkout: three-way pill handoff selector for Delivery, Take away and Dine in; collect the information relevant to the selected option, with transparent totals, delivery-charge disclaimer, order confirmation and WhatsApp prefilled order message.

## Admin
- Private /admin route not linked from public navigation and excluded from routes manifest.
- Authenticated admin foundation with dashboard overview and usable session-local content-management surfaces for menu products, categories, deals and blog posts, plus orders and other management sections.
- Include loading, empty, error, confirmation and success states; no fake successful persistence.

## Data and integrations
- Server and managed database enabled.
- Keep schema/API boundaries ready for menu, deals, orders, reviews, blog, FAQ and gallery content.
- WhatsApp handoff may open a prefilled message; order persistence must be clearly separated from the visual preview if backend wiring is not complete.

## Quality
- Semantic HTML, responsive behavior, keyboard/focus support, useful alt text, reduced motion, route manifest, no horizontal overflow.
- Do not claim production deployment or complete backend verification until checked.
