# ClosingCompass

A single-page web app that generates a closing checklist for Ontario, Canada home buyers (and a parallel workflow for builders/developers). All data is stored in your browser — no server, no signup beyond a local account.

## What it does

- Auto-generates a closing checklist based on your closing date (~40 buyer tasks / ~18 builder tasks)
- Tracks multiple properties per account
- Supports four home types: Single Detached, Semi-Detached, Townhome, Condo
- Stores contacts (lawyer, mortgage broker, inspector, builder, etc.)
- Lets you upload documents (APS, insurance, floor plans, etc.) up to ~4 MB per property
- Lists Ontario-specific links: Tarion, HCRA, Hydro providers, Enbridge, Enercare, ServiceOntario, Canada Post, MPAC, and more
- Lets you add co-purchasers (spouse, partner, family) with relationship and contact info
- Exports a printable / PDF-ready checklist for lawyer or builder meetings
- In-app reminders for upcoming and overdue items
- Delete a property (with typed-confirmation prompt) when no longer needed
- Export / import your data as a JSON file for sharing with a co-purchaser

## How to use

Just open `index.html` in any modern browser. Or visit the hosted version on GitHub Pages (link in repo description).

## Prototype limitations

- All data lives in your browser only — no cloud sync, no multi-device login
- In-app reminders only (email reminders would need a backend)
- Document storage capped at ~4 MB per property (browser localStorage limit)
- Sharing a property with a co-purchaser is done via JSON export/import, not real-time sync

A future hosted version would add real accounts, email reminders, and live multi-device sharing.

## Tech

Pure HTML / CSS / JavaScript — single file, no build step, no dependencies.
