# My Daily Tracker — Android PWA

## Included
- Daily check-in: weight, waist, steps, water, sleep, shift, puja and notes
- Food diary with per-portion calories and protein calculations
- Exercise and Oracle DBA study logs
- Daily routine checklist and custom tasks
- Weekly/monthly reports
- JSON backup/restore and CSV export
- IndexedDB local storage and daily local snapshot
- Installable PWA shell and offline caching

## Run / install
A PWA must be served from HTTPS (or localhost) for installation and service workers.
1. Upload the contents of this folder to a static HTTPS host you control, or run a local development server.
2. Open the HTTPS URL in Chrome on Android.
3. Use Chrome menu → Install app / Add to Home screen.
4. Open the installed app and enter your daily data.

For a quick local test on a computer with Python:
`python -m http.server 8000`
Then open `http://localhost:8000` on that computer.

## Data and backup
- Records are stored in IndexedDB in the browser profile on this device.
- A local snapshot copy is refreshed once per date when the app is opened (the latest daily snapshot is retained in the app's local database). Browser background execution is not guaranteed, so open the app daily.
- Tap Backup → Create backup file to export a portable JSON file. Save it to a safe location (e.g. device Downloads and a separate cloud/PC location if desired).
- Restore backup replaces matching dates.
- Export CSV for spreadsheet analysis.
- Clearing browser site data may erase local records. Export regularly.

## Important limitations
- Steps, sleep and meals are manual entry in this version. Automatic phone health integration is not included.
- The calorie and protein values are only as accurate as the values entered. Use package labels or reliable nutrition references for portions.
- The default targets (1,750 kcal, 100 g protein, 8,000 steps, 2.5 L water) are editable starting targets, not medical prescriptions.
