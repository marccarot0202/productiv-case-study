# Productiv

**A self-hosted dashboard for planning, budgeting and market context.**

I built Productiv so I could see my tasks, reminders, monthly expenses and financial news in one place. The most useful view for me is the calendar: I can see both what I need to do and which economic releases are due that day.

## What it does

- **Daily planning:** monthly calendar, selected-day view, tasks, reminders and progress indicators.
- **Monthly budgeting:** income and outgoings, fixed versus variable expenses, and a category breakdown.
- **Market context:** a watchlist grouped by asset class, short trend charts, update timestamps and a news feed grouped by topic.

## How it works

- **Frontend:** HTML, CSS and modular JavaScript. The browser keeps a local copy of the app's state so the core planning tools remain usable when the server is unreachable.
- **Backend:** Python 3 using the standard library's threaded HTTP server. It serves the frontend, handles state synchronisation and fetches external market data and RSS feeds.
- **Persistence and deployment:** the server saves state to a JSON file rather than a separate database. I run the application as a systemd-managed service on Linux.

## Engineering highlight: keeping changes from two devices

Replacing the entire server state would let one device overwrite edits made on another. Instead, Productiv merges updates item by item. Timestamps resolve conflicts on the same item, so edits to different items can survive even when devices reconnect at different times. Deleted items are kept temporarily as deletion markers so a device returning with an older copy does not restore them.

The UI shows whether changes are synced, still syncing or stored locally while the app is offline.

## Portfolio scope

This is a documentation-only case study. There is no public instance, and the application source, server configuration and personal data are not included.
