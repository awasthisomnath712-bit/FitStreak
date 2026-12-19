# FitStreak – Fitness and Activity Tracker

FitStreak is a responsive, browser-based activity tracker built for the IAIB 2026 Health and Fitness brief.

## Live app
Add your deployed public URL here after publishing.

## Features
1. Add an activity with date, activity type, active minutes and energy-after-activity rating.
2. Save and display history newest-first. Data persists in browser localStorage after refresh/reopen on the same browser/device.
3. Edit and delete saved records. Dashboard values recalculate automatically.
4. Search by activity and filter by activity type and date range.
5. Set a weekly active-minutes goal. Dashboard shows total minutes in the last 7 days, active days, activity-type chart and goal progress.
6. Smart alerts: detects a 3-day inactive period using dates and calculates minutes remaining to the weekly goal.

## Validation
- Required fields cannot be blank.
- Minutes must be a positive whole number (maximum 1440 per entry).
- Energy rating must be 1–5.
- Future dates are rejected.
- Weekly goal must be between 1 and 10080 minutes.

## Technology and tools used
- HTML5
- CSS3 (responsive layout)
- Vanilla JavaScript
- Browser localStorage (local data persistence)
- No external libraries, APIs, accounts or server are required.

## Run locally
Open `index.html` in a modern browser. The app works on phone and laptop. Entries are stored locally in the browser and do not sync between devices.

## Deploy
Upload `index.html` to a static hosting service such as GitHub Pages. Keep the repository public if required by the event. After deployment, open the live URL in an incognito/private window to confirm it works without login.

## Privacy and limitations
The app stores activity entries only in the current browser's localStorage. Do not enter sensitive personal or medical information. The smart coach uses simple date and goal rules; it is not medical advice and does not connect to an AI model or wearable device.
