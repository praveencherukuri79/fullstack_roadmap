## Chapter 4 — Web Platform

### HTML

- **Semantic HTML**: Use elements for meaning (`<button>`, `<nav>`, `<main>`) not just styling.  
  **Real‑world signal**: Better accessibility, SEO, and fewer custom JS hacks.

- **Accessibility**: Make UIs usable with keyboard, screen readers, high contrast, etc.  
  **Real‑world signal**: Enterprise customers require it; audits fail without it.

- **ARIA roles**: Add semantics when native HTML can’t express them.  
  **Real‑world signal**: Overusing ARIA breaks screen readers; prefer native elements first.

- **SEO basics**: Crawlable HTML, correct metadata, meaningful content structure.  
  **Real‑world signal**: JS-only pages can rank poorly unless server-rendered or pre-rendered.

#### Snippet: accessible button + live region

```html
<button type="button" aria-describedby="saveHint">Save</button>
<p id="saveHint">Saves your profile changes.</p>

<div aria-live="polite" id="status"></div>
<script>
  document.querySelector("button").addEventListener("click", () => {
    document.getElementById("status").textContent = "Saved!";
  });
</script>
```

---

### CSS

- **Box model**: Content + padding + border + margin; affects layout math.  
  **Real‑world signal**: “Why is this 300px wide?” because padding adds width unless `border-box`.

- **Cascade & specificity**: Which rule wins.  
  **Real‑world signal**: You fight `!important` when specificity is poorly managed.

- **Flexbox / Grid**: Flex = one-dimensional layout; Grid = two-dimensional layout.  
  **Real‑world signal**: Grid simplifies complex dashboards; Flex is great for rows/columns.

- **Responsive design / media queries**: Adapt layout to screens and inputs.  
  **Real‑world signal**: Mobile-first prevents “desktop UI squeezed into phone.”

- **CSS variables / theming**: Runtime theme switching via `--tokens`.  
  **Real‑world signal**: Dark mode, white-labeling, design systems.

- **Performance pitfalls**: Expensive selectors, large repaints, animating layout properties.  
  **Real‑world signal**: Janky scrolling and missed frames on low-end devices.

#### Snippet: theming + grid layout

```css
:root { --bg: white; --fg: #111; }
[data-theme="dark"] { --bg: #0b0f14; --fg: #e8eef6; }
body { background: var(--bg); color: var(--fg); }

.dashboard {
  display: grid;
  grid-template-columns: 240px 1fr;
  gap: 16px;
}
```

---

### Browser internals

- **Rendering pipeline**: Style → layout → paint → composite.  
  **Real‑world signal**: Changing layout-affecting properties triggers more work.

- **Reflow vs repaint**: Reflow = layout recalculation; repaint = pixels update.  
  **Real‑world signal**: Reading layout (`offsetWidth`) after writing styles forces sync layout (layout thrash).

- **Critical rendering path**: The minimal work to paint the first useful UI.  
  **Real‑world signal**: Optimize CSS/JS loading to improve LCP/INP.

- **Caching**: Browser caches based on headers (ETag, Cache-Control).  
  **Real‑world signal**: Bad caching causes slow repeat visits and higher server load.

- **Storage**:
  - `localStorage`: simple, synchronous, small.
  - `sessionStorage`: per-tab lifetime.
  - `IndexedDB`: async, larger, structured data.
  **Real‑world signal**: `localStorage` can jank the main thread; use IndexedDB for larger data.

#### Snippet: caching headers + storage choice

```http
# Static asset response (ideal for hashed filenames)
Cache-Control: public, max-age=31536000, immutable
ETag: "a1b2c3"
```

```js
// Avoid localStorage for large JSON blobs; use IndexedDB libraries for bigger data.
localStorage.setItem("theme", "dark");
```

---

### Interview questions (no-coding) — with answers

1) **How does semantic HTML affect real-world outcomes (not just “best practice”)?**  
**Answer:** It improves accessibility, SEO, and maintainability. Real-world: using a real `<button>` gives keyboard support, focus behavior, and ARIA semantics for free; a clickable `<div>` often fails audits and requires extra JS to behave properly.

2) **How do you approach accessibility on a team building fast?**  
**Answer:** Shift left: use component libraries with accessible defaults, add linting/a11y checks, and test keyboard navigation as a routine. Real-world: teams that treat a11y as “final QA” ship regressions constantly; teams that bake it into components almost “get it for free.”

3) **What’s an example of misusing ARIA?**  
**Answer:** Adding ARIA roles to elements that already have semantics, or creating fake controls. Real-world: adding `role="button"` to a `<div>` without correct keyboard handling can be worse than leaving it alone; screen readers may announce it as a button but it’s not operable.

4) **What’s “reflow/layout thrash” and why does it matter?**  
**Answer:** It happens when code alternates reading layout and writing styles, forcing the browser to recalculate layout repeatedly. Real-world: a chat app that measures element sizes in a loop while mutating DOM can drop frames and feel sluggish on mid-range phones.

5) **How do you decide between Flexbox and Grid?**  
**Answer:** Flexbox for one-dimensional flows (rows/columns); Grid for two-dimensional layouts with explicit tracks. Real-world: a dashboard with side nav + content + widgets is usually easier with Grid; a toolbar with aligned items is perfect for Flex.

6) **What CSS patterns help theming at scale?**  
**Answer:** Design tokens via CSS variables, avoid hardcoded colors, and define semantic tokens (e.g., `--surface`, `--text`) not literal values. Real-world: product rebrands become hours instead of weeks.

7) **Why can `localStorage` hurt performance?**  
**Answer:** It’s synchronous and blocks the main thread, especially with large values. Real-world: on slower devices, reading/writing big blobs can cause noticeable input lag; IndexedDB is async and scales better.

8) **How do caching headers translate into fewer outages?**  
**Answer:** Good caching reduces origin load and smooths traffic spikes. Real-world: a CDN caching static assets prevents your app servers from being overwhelmed during a marketing launch.

9) **How do you balance SEO with modern SPA patterns?**  
**Answer:** Use server-side rendering or pre-rendering for key pages, ensure meaningful HTML is delivered, and avoid hiding critical content behind client-only rendering. Real-world: documentation and marketing pages often need SSR; authenticated app surfaces may not.

10) **What browser metrics are most aligned with user experience?**  
**Answer:** Focus on interaction latency and rendering stability (e.g., INP, CLS, LCP). Real-world: users complain about “laggy” UIs when INP is poor, even if the app’s API response time is fine.


