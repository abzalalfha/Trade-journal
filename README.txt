TRADEJOURNAL — INDIAN OPTIONS PERFORMANCE TERMINAL
===================================================

WHAT'S INCLUDED
- Premium responsive dark-mode interface for Indian options journaling
- Offline-first trade entry, trade history, editing/deleting and screenshot attachments
- Instruments: NIFTY, BANKNIFTY, FINNIFTY, SENSEX, plus custom/other instruments
- CE/PE tracking, strike, expiry, quantity in total units, entry/exit prices and charges
- Trade thesis: setup, market bias/condition, confirmation, invalidation, confidence and entry reason
- Post-trade reflection: execution quality, what went right/wrong and next-time lesson
- Monthly P&L calendar, daily P&L bars and cumulative net P&L curve
- Win/loss distribution, strategy/mistake/instrument/psychology analysis
- Daily trading journal and discipline checklist
- Weekly reports with P&L, win rate, profit factor, setup/strategy analysis, mistakes, scorecard and week-over-week comparison
- Local rule-based trading coach and personal lesson library
- Copy, print and save weekly reports as PDF through the browser print dialog
- JSON export/import backup
- Optional Supabase email/password sign-in and manual sync, inherited from the original app

IMPORTANT ABOUT THE COACH
The coach currently uses transparent, local rule-based analysis of saved journal fields. It is not a hosted generative AI model and does not connect to a broker or live market feed. It never fabricates live index prices or missing chart context. This keeps the journal usable offline and avoids requiring an AI API key. Weekly reports are generated when the Reports page is opened or when Generate report is pressed; a browser-only offline app cannot run a background Saturday job while it is closed.

IMPORTANT CALCULATION
Net P&L = (Exit price - Entry price) × total quantity - charges for Long.
Net P&L = (Entry price - Exit price) × total quantity - charges for Short.
Enter total quantity in units, not number of lots. Verify instrument lot sizes yourself; lot sizes can change and are not automatically fetched in this app.

RUN ON WINDOWS
1. Extract the ZIP to a folder.
2. Open Command Prompt in that folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000 in Edge or Chrome.
5. Optionally install it using the browser's Install App option.

RUN ON IPHONE
1. Host the extracted static files on an HTTPS static host (for example GitHub Pages).
2. Open the HTTPS URL in Safari.
3. Tap Share > Add to Home Screen.
4. Local IndexedDB data is stored separately on each device. Use JSON backup/restore to move data between devices unless you configure the optional Supabase sync.

OFFLINE & PRIVACY
- The app is offline-first after its first successful load and service-worker caching.
- Trades and screenshots are stored in browser IndexedDB on the device.
- Daily reflections are stored in browser local storage.
- No broker connection, live data feed or external AI service is included.
- Optional Supabase sync sends data to your own Supabase project only after you configure and sign in.
- Export JSON backups regularly. Clearing browser data may erase local journal records.

DATA SAFETY
This upgrade retains the existing IndexedDB database name and trade store. New trade fields are additive; existing trade records remain readable. Test with sample records and export a backup before relying on the journal as your only record.

This application is an educational record-keeping tool, not investment advice or an automated trading system.
