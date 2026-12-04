# Project memory

## Product intent & audience

- Personal website at `keniad1109.me`; a personal showcase/intro site rather than a product.
- Audience: general visitors on laptops and smartphones; requirements emphasize proper multi-device rendering.
- Site now has three pages: home, About, and Journal (About and Journal serve as the required 2+ inter-page links).

## Brand personality & voice

- Clear, sensible, polished English copy (explicit requirement); friendly personal tone inferred.

## Visual design & UX direction

- Color scheme built around `#F4C2C2` (soft pink) and `#89CFF0` (baby blue) — pastel palette drives accents/backgrounds in both themes.
- Hero layout: fall image displayed beside the main introductory text (side-by-side on wide screens; infer stacking on mobile).
- Light and dark mode both supported, with the palette adapted per theme.
- Custom page title and a favicon logo appear on the browser tab.
- Home page has enough content to fill a full screen.

## Decisions, constraints & rationale

- Multi-page setup required careful build config so About and Journal are included in production output as well as dev view — keep this when adding pages.
- Favicon and page titles implemented across all three pages.
- No `.bolt/prompt` exists; user requests are provided per-message.

## Open questions & assumptions

- Assumption: fall image is the primary visual identity; no other brand assets provided.
- Unconfirmed whether more pages/content (blog posts on Journal, resume, contact) will be added later.
- Whether the pastel palette should extend to future components/themes beyond the initial two.