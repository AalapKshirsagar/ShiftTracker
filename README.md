# 🚕 Taxi Shift Tracker

My mom is a taxi driver. At the end of a long day she'd forget to write down her trips, lose track of what each driver earned, or just not have time to keep a log. I built this so she doesn't have to think about it — open it, tap a few fields, done.

---

## What it does

A simple web app for taxi owners and drivers to log trips, track daily earnings, and see how each driver is performing — all without needing an account, a backend, or an internet connection.

---

## Features

**Shift tracking**
- Start and stop a shift with a live running timer
- Assign each shift to a specific driver before it begins

**Trip logging**
- Log pickup, drop-off, fare, distance, payment type (cash / card / app), time, and notes
- Trips are linked to the driver who completed them

**Driver management**
- Add multiple drivers with name and role (owner or driver)
- Each driver gets a color-coded avatar and their own stats

**History with filters**
- Browse all past trips grouped by day
- Filter by driver and/or date range to see exactly who did what

**Stats dashboard**
- All-time earnings, trip count, average fare, and total distance
- Breakdown by payment type (cash, card, app)
- Best earning days at a glance
- Filter the entire stats view by individual driver

**Export**
- Download all trip data as a CSV file — easy to open in Excel or share with an accountant

**Settings**
- Set a custom business name that appears at the top of the app

---

## Tech

- Vanilla HTML, CSS, and JavaScript — no framework, no dependencies
- All data is saved in the browser using `localStorage`, so nothing is lost between sessions
- Works fully offline once loaded

---

## Getting started

1. Open the app in any browser
2. Go to the **Drivers** tab and add your name and any other drivers
3. Hit **Start shift**, pick the driver, and begin your day
4. After each trip, tap **Add trip** and fill in the details — takes under 30 seconds
5. Check **Today**, **History**, and **Stats** whenever you want a summary

---

## Why no backend?

Taxi drivers don't want to create accounts or worry about where their data goes. Keeping everything local means it's instant, private, and works without Wi-Fi.

---

Built by Aalap · Antwerp, Belgium
