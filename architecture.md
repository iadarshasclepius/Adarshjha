# Architecture and design

## Architecture

This is a browser-only static site served from `public/`. `index.html` is the page shell, `style.css` contains the responsive visual system and ticker animation, `script.js` implements catalogue/cart/WhatsApp interactions, and `products.json` provides the catalogue data. Product images and other local assets live under `public/img/`; original YouTube embeds remain in the page. No application server, database or private credential is required. The development preview uses Python's static HTTP server; publication uploads `public/` as static output.

## Design

- **Design movement:** Modern Indian wellness retail with Flipkart-like discovery and a calm editorial feel.
- **Core principles:** Easy discovery, clear ordering, responsive video browsing, honest product and testimonial context.
- **Color philosophy:** Clean whites and airy blue-green backgrounds with blue calls to action.
- **Layout paradigm:** Compact commerce header, product-led cards and clearly separated customer/business video sections.
- **Signature elements:** Soft-gradient hero, floating product illustration and pill-shaped category controls.
- **Interaction philosophy:** Fast search and clear cart actions; external WhatsApp messages open only on deliberate visitor actions.
- **Animation:** Gentle product motion, card hover feedback and a reduced-motion-aware business-options marquee.
- **Typography:** DM Sans for interface text, Outfit for headings.
- **Brand essence:** A welcoming catalogue for local wellness-product discovery; clear, calm, helpful.
- **Brand voice:** Informative, never promising a health outcome or a specific income result.
