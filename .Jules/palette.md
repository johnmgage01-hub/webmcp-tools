## 2024-05-24 - Accessibility for Icon-only Buttons
**Learning:** Icon-only buttons (like pagination arrows) lack descriptive text, making them unreadable for screen reader users and confusing for visual users who may not understand the symbol. Without `aria-label`, screen readers may read the literal character (e.g., "left pointing double angle quotation mark") or nothing at all.
**Action:** Always add `aria-label` for screen readers and `title` attributes (for hover tooltips) to icon-only buttons to ensure they are fully accessible and usable for all users.
