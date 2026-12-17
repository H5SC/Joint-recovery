# Joint Recovery

A free daily log for knee and hip replacement recovery. It times exercise holds, tracks CPM, ice, medicines, pain and sleep, and builds a PDF report to share with your physical therapist.

Joint Recovery is a log, not medical advice. Always follow your surgeon's and physical therapist's instructions. For warning signs such as fever, calf pain or chest pain, call your surgeon's office or 911.

## Two ways to use it

| | Web app | In your Claude account |
| --- | --- | --- |
| What you need | A phone with a web browser | A Claude account |
| Setup | Open a link | Upload `index.html` to Claude |
| Where your data lives | Only on your phone, in that browser | Saved to your Claude account |
| Reads food and medicine labels from photos | No | Yes |
| Garmin sleep and steps | No | Optional, with athletedata |

## Option 1: Web app

**App link:** [jointrecovery.vercel.app](https://jointrecovery.vercel.app/)

1. Open the link on your phone. No account or sign-in is needed.
2. Add it to your home screen so it opens like an app and works offline:
   - iPhone or iPad (Safari): Share button, then **Add to Home Screen**.
   - Android (Chrome): the ⋮ menu, then **Add to Home screen** or **Install app**.
3. Complete the **Welcome** setup: surgery date (it can be in the future), knee or hip, side, what time your day starts, and whether you use a CPM machine or a cold therapy machine. Tap **Start**.
4. Edit the starter exercises to match your therapist's sheet. CPM details, extra cardio and your day's finish time are in Settings (gear icon).

Always open the app from the same icon and browser. Your log is saved in that browser only.

## Option 2: In your own Claude account

The Claude version is the same `index.html` running as a Claude artifact. It saves your log to your Claude account, reads labels and your PT sheet from photos, and can optionally sync Garmin data.

1. Download `index.html` from this repo (open the file, then **Download raw file**), or clone it:
   `git clone https://github.com/H5SC/Joint-recovery.git`
2. Open [claude.ai](https://claude.ai), start a new chat, and attach `index.html`.
3. Send this message:

   ```
   Create an artifact from the attached index.html exactly as it is, without changing the code. Name it Joint Recovery. Turn on the capabilities it needs: a per-user database, user identity, file downloads, and image reading.
   ```

4. Open the artifact Claude creates and complete the Welcome setup. It starts private to you.

Each photo Claude reads uses some of your Claude plan's usage. Check what it read against the label.

### Optional: Garmin sleep and steps

Requires a Garmin watch and the third-party **athletedata** connector (its sign-up and any subscription are separate from this project).

1. Add the athletedata connector in Claude and connect your Garmin account in athletedata.
2. Ask Claude:

   ```
   Add the athletedata connector to my Joint Recovery artifact, with only the garmin_get_sleep and garmin_get_daily_summaries tools.
   ```

3. In the app's Health tab, tap the Garmin sync button.

Without the connector, you can attach Garmin Connect screenshots on the Health tab and Claude reads the numbers from them.

## Using the app

| Tab | What you do there |
| --- | --- |
| Today | Daily schedule, exercise timer, CPM sessions, ice, extra cardio, notes |
| Health | Pain, medicines, swelling, walking, sleep and steps, water and bowels, food, warning signs |
| Care | Pre-surgery checklist, visits with knee flex, appointments, questions for your care team, milestones, incision photos |
| Progress | Daily and weekly completion, CPM and flex trends, PDF for your therapist |

- **Plan today** checkboxes drop an exercise for the day; unchecked exercises don't count for or against that day.
- A day is 100% when the minimum sets for each planned exercise are done.
- Medicines are added in Settings with doses and times, and can be turned off when a prescription changes.
- Ticking an appointment as done turns it into a logged visit.
- **Pre-surgery checklist:** enter a future surgery date and the app counts down to surgery and shows a prep checklist (buy or borrow, home setup, help, medical and paperwork, bag and day before) at the top of the Care tab. After surgery it folds into a card on the Care tab. Items can be added, removed and restored.

## Privacy and backups

The web app sends nothing to a server; everything stays in the phone's browser (localStorage, plus IndexedDB for photos). In Settings, open **Backup** to download a backup file, and use **Restore a backup file** to move to a new phone or into the Claude version. Clearing browser data can erase the web app's log, so back up regularly.

## For developers

- `index.html` is the whole app: one self-contained file, vanilla JavaScript, no build step. It runs as a plain web page or as a Claude artifact (it detects `window.claude`).
- `manifest.webmanifest`, the icons and `sw.js` handle home-screen install and offline use.
- `vercel.json` sets no-cache headers so updates show up.
- Deploy on Vercel with Framework = Other, no build command, output = root, or run `npx vercel --prod` in this folder. Any static host works.
- The PDF report loads jsPDF and jspdf-autotable from cdnjs the first time it is used.
