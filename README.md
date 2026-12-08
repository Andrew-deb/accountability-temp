# Accountability Group Dashboard

**Live dashboard:** https://andrew-deb.github.io/accountability-temp/

A simple dashboard for our accountability group. It shows how each member is doing on their daily tasks and how the group is doing overall. No sign-in needed.

## Personal links

Add `?m=` and your first name to open the dashboard on your own page:

| Member  | Link |
|---------|------|
| Andrew  | https://andrew-deb.github.io/accountability-temp/?m=andrew |
| Samuel  | https://andrew-deb.github.io/accountability-temp/?m=samuel |
| Destiny | https://andrew-deb.github.io/accountability-temp/?m=destiny |
| Kehinde | https://andrew-deb.github.io/accountability-temp/?m=kehinde |

## What it shows

- **My performance:** tasks completed, tasks reported, current and best streak, last report, a 7-day streak strip, a day-by-day trend, and which habits are slipping.
- **Group overview:** group completion and reporting, the longest current streak, who is worth a check-in, and a card for each member. Click a card to open that member's page.
- **Period filter:** since tracking began, this week, last 7 days, last 30 days, or a custom date range.
- **⟳ button:** reloads the latest numbers. The page also refreshes by itself every 5 minutes.

## Streak rules

- At least 80% of the day's applicable tasks completed: streak **+1**
- Everything reported but under 80%: streak **held**
- Under 80% and some tasks not reported: streak **resets**
- Today and the 2 days before it stay open for late reports, so they can only add to a streak.

The coordinator sets the threshold, the late-reporting window and the colour cut-offs in the tracker's **Settings** tab.

## How it works

This repository holds only the page (`index.html`). It contains no group data. Each time the page loads, it requests the latest numbers from a Google Apps Script web app that reads the group's tracker sheet. When members update their tabs, the dashboard picks up the change automatically, and nothing needs to be uploaded here.

Change `index.html` only to change how the dashboard looks. The numbers and rules come from the tracker sheet and its Apps Script.
