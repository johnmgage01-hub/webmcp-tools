## 2026-07-20 - Missing ARIA Labels on Symbol-Only Controls
**Learning:** Symbol-only controls (like `«`, `‹`, `›`, `»` used for pagination) are inherently inaccessible to screen reader users if they lack proper ARIA labeling, as the symbols themselves convey visual rather than semantic meaning.
**Action:** Always ensure that buttons relying purely on symbols or icons include an explicit `aria-label` describing their function (e.g., "First page", "Previous page").
