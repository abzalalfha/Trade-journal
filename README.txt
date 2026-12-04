TRADE JOURNAL — PROFESSIONAL REDESIGN

This is a visual redesign of the existing Indian options trading journal.

WHAT CHANGED
- Rebuilt the visual system with a professional dark trading-terminal aesthetic.
- Added a fixed desktop workspace navigation and a compact mobile bottom navigation.
- Refined typography, spacing, cards, KPI hierarchy, forms, tables, charts, calendar, reports and coach panels.
- Improved responsive layouts for desktop, tablet and iPhone screens.

WHAT WAS PRESERVED
- Existing trade data model and IndexedDB storage.
- Existing trade calculations, forms, screenshots and edit/delete flows.
- Existing analytics, strategy breakdowns, weekly reports, coaching logic and backup/restore.
- Existing PWA manifest and service worker.

RUN / HOST
Open index.html locally, or publish the folder contents to GitHub Pages. For best PWA/offline behaviour, use HTTPS hosting (GitHub Pages is HTTPS).

DATA & PRIVACY
The app's local-first data remains stored in the browser on the device. The hosted app source is public when using a public GitHub Pages repository. Cloud sync, if configured, depends on the existing Supabase project and its authentication / row-level security settings.

NOTE
This release focuses on a complete visual redesign while preserving the existing app logic. No live market feed or external AI API has been added.
