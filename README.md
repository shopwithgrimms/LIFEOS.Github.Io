# Lunch

A free, private weight-loss companion that runs entirely in your browser. No account, no server, no ads. Your data never leaves your device.

Lunch is one `index.html` file, so you can host it for free on GitHub Pages and install it on your phone like an app.

<p align="center">
  <img src="screenshots/01-dashboard.png" width="230" alt="Dashboard with today's missions">
  <img src="screenshots/02-nutrition.png" width="230" alt="Nutrition food diary">
  <img src="screenshots/03-fitness.png" width="230" alt="Fitness today screen">
</p>
<p align="center">
  <img src="screenshots/04-progress.png" width="230" alt="Progress and weight trend">
  <img src="screenshots/05-journey.png" width="230" alt="8-week journey map">
  <img src="screenshots/06-wellness.png" width="230" alt="Wellness water tracker">
</p>

*Screenshots use the built-in sample data.*

## What's inside

The app has six sections in the bottom bar.

| Section | What you can do |
| --- | --- |
| **Dashboard** | Daily missions, a daily-goal ring, a low-energy "smaller plan" mode, a preview of tomorrow, your streak and your next milestone. |
| **Nutrition** | Food diary (type "2 eggs, toast, banana" to add quickly), food library, daily summary and satisfaction notes, weekly view, insights, meal plans, recipes, grocery lists, pantry and meal prep. |
| **Fitness** | Today's workout, calendar, workouts, exercise library, programs and personal records. Workout sounds are made in the page, and the screen stays awake during a workout. |
| **Progress** | Weight trend, monthly and yearly views, body measurements, size projections, awards, printable reports and health and fitness summaries. |
| **Journey** | An 8-week guided plan with a milestone map, goals, programs, schedule, weekly reviews and challenges. |
| **Wellness** | Water, sleep, movement, habits, mind, short lessons, goals and reflection. |

Settings (the round button at the top right) cover your profile, calorie and macro goals, goal date and pace, what counts toward your daily ring, backup and restore, and starting over.

Calorie goals use the Mifflin-St Jeor estimate as a starting point. You can also set your own number. Units can be US (lb, ft) or metric (kg, cm).

## Privacy

- Everything is stored in your browser's database (IndexedDB) on your device.
- No account, no tracking, no network requests to other sites. The app works offline once it has loaded.
- You can download a backup file and restore it later. Clearing your browser data erases your logs, so download a backup first if you care about them.

## Try it without entering anything

On the welcome screen, tap **Explore with sample data**. It fills the app with about six weeks of made-up data. Your real data is kept safe and comes back when you exit the sample.

## Put it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload every file from this folder to the **root** of the repository: `index.html`, `manifest.webmanifest`, `sw.js` and the four `icon-*.png` files. The `screenshots` folder and this README are optional for the app but good to keep.
3. Open **Settings → Pages**, choose **Deploy from a branch**, pick your main branch and the `/ (root)` folder, then save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

All file paths in the app are relative, so it works inside a repository sub-path like this.

## Install it on your phone

- **iPhone or iPad (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the menu and tap **Install app** or **Add to Home Screen**.

It then opens full screen with its own icon and keeps working without a connection.

## Run it on your computer

Opening `index.html` directly works, but offline install only works over `http://` or `https://`. To test everything locally:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Updating the app

Replace `index.html` and push. The service worker loads the page from the network first, so people get the new version the next time they open the app with a connection, and the saved copy is used when they are offline. If you change the icons or the manifest, change `CACHE = 'lunch-v1'` in `sw.js` to a new name (for example `lunch-v2`) so devices drop their old saved files.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: layout, styles, code and built-in food list. |
| `manifest.webmanifest` | Lets phones install it as an app (name, colours, icons). |
| `sw.js` | Service worker for offline use. |
| `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons. `icon.svg` is the source drawing. |
| `screenshots/` | Images used in this README. |

## Known limits

- No barcode scanner, and the built-in food list is small (about 110 foods). You can add your own foods.
- No accounts or sync, so data lives on one device and browser. Use backup and restore to move it.
- No link to Apple Health or Google Fit, so steps and workouts are entered by hand.
- For adults (18+). Lunch gives estimates, not medical advice. Talk to a doctor before starting a weight-loss plan, especially if you are pregnant or have a medical condition or an eating disorder.
