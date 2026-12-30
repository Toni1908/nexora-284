# Fitness Dashboard

An editable, GitHub Pages-ready personal fitness dashboard.

## Files
- `index.html` — dashboard layout, heatmap and in-page editors
- `styles.css` — styling and responsive layout
- `workouts.js` — original/default weekly programme

## Publish with GitHub Pages
1. Create a GitHub repository (for example `fitness-training-plan`).
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Edit the dashboard on the website
- **Edit profile:** change current weight, height, target weight and goal.
- **Edit workout plan:** choose a day, change its title/focus/note, edit exercise names, sets/reps, instructions and cues, add exercises or remove them. Save each day after editing.
- **Restore original plan:** available in the workout editor. It restores the starter programme but keeps profile details and completion history.

Edits are saved in the current browser using `localStorage`; no source-code editing is needed for normal updates.

## Workout heatmap
- Press **Mark complete** after finishing today's session. The matching square and completion count update immediately.
- Press **Undo completion** to reverse it.
- Past training-day squares can also be selected to correct the record.
- Sundays are rest days and excluded from missed-workout counts.

## Data and backup limitation
Profile, programme edits and completion history are stored locally in the browser. They do not sync automatically between devices or browsers. Clearing browser site data may erase them. Keep a copy of your edited website or export/backup your data before changing devices. Cloud sync can be added later if desired.

## Training safety
This is a draft training plan, not a medical assessment. Given the history of ankle surgery and heels lifting during squats, get a physiotherapist's assessment before adding loaded squats, jumps or running intervals. Do not force ankle range.
