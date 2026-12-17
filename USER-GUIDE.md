# Joint Recovery user guide

Updated Dec 17, 2026

## What Joint Recovery is

Joint Recovery is a free daily log for people recovering from a knee or hip replacement. It times your exercise holds, tracks CPM, ice, medicines, pain and sleep, and builds a PDF report you can give your physical therapist.

There are two ways to use it:

|  | Web app | In your Claude account |
| --- | --- | --- |
| What you need | A phone with a web browser | A Claude account |
| Setup | Open a link | Upload one file to Claude |
| Where your data lives | Only on your phone, in that browser | Saved to your Claude account |
| Reads food and medicine labels from photos | No | Yes |
| Garmin sleep and steps | No | Optional, with athletedata |
| Cost | Free | Free app; photo reading uses your Claude usage |

Joint Recovery is a log, not medical advice. Always follow your surgeon’s and physical therapist’s instructions. For warning signs like fever, calf pain or chest pain, call your surgeon’s office or 911 rather than just logging them.

## Option 1: Use the web app on your phone

The web app needs no account and no sign-in. Open the link and start logging.

**App link:** [jointrecovery.vercel.app](https://jointrecovery.vercel.app/)

### Add it to your home screen

Adding it to your home screen makes it open full screen like a normal app, and it keeps working offline once it has loaded.

- **iPhone or iPad (Safari):** open the link, tap the Share button, then tap **Add to Home Screen**.
- **Android (Chrome):** open the link, tap the ⋮ menu, then tap **Add to Home screen** or **Install app**.

Always open the app from the same icon and browser. Your log is saved in that browser, so a different browser or phone starts empty.

### First-time setup

The first time you open it, a **Welcome** screen asks a few questions. You can change every answer later in Settings.

1. **About your surgery:** your name (optional), surgery date (it can be in the future), procedure (knee or hip), side, and what time your day starts.
2. **What you use at home:** tick the starter exercise list, a CPM machine, and a cold therapy machine if you use them.
3. Tap **Start**. The app builds your daily schedule from these answers.
4. Moving from another phone? Tap **Restore a backup file** instead (see Backups below).

The starter list holds five common knee exercises: ankle pumps, quad sets, ball squeeze, calf stretch and heel slides. Edit them to match the sheet your therapist gave you. CPM details (start date, angle, daily increase), extra cardio and your day’s finish time are in Settings.

## Using the app day to day

Four tabs run along the bottom: **Today**, **Health**, **Care** and **Progress**. The gear icon at the top opens **Settings**. Use the arrows by the date to log a past day.

| Tab | What you do there |
| --- | --- |
| Today | Follow the daily schedule, run the exercise timer, log CPM sessions, ice and extra cardio, and add notes |
| Health | Daily check-in: pain, medicines taken, swelling, walking, sleep and steps, water and bowels, food, warning signs |
| Care | Pre-surgery checklist, PT and other visits with knee flex, appointments, questions for your care team, milestones, incision photos |
| Progress | Daily and weekly completion, CPM and flex trends, and the PDF for your therapist |

### Exercises and the timer

- Tap **Start** on an exercise to open the timer. It counts each hold, the rest between reps, and the rep you are on, with beeps and optional spoken cues.
- Use the **Plan today** checkboxes to drop an exercise you are skipping today. Unchecked exercises don’t count for or against that day’s score.
- Tap **Edit** on an exercise to change its name, reps, sets, hold time or times per day, or add and remove exercises.
- A day counts as 100% when you finish the minimum sets for each planned exercise.

### CPM, ice and cardio

- **CPM:** start a session and the app shows today’s angle, which rises by your daily increase. Pause it if you need a break.
- **Ice:** start a 30-minute countdown for an ice pack or a cold therapy machine. Change the length in Settings.
- **Cardio:** log minutes on a bike or under-desk elliptical toward a daily goal you set.

### Medicines

Add each medicine in Settings with its dose and the times you take it. Turn one off when your prescription changes; its past doses stay in your log. On the Health tab, tap a dose to mark it taken. With the app open, it can chime when a dose is due.

### Visits, appointments and milestones

- Log each visit with its type (physical therapy, laser therapy, doctor visit, or your own) and the knee flex measured. You can log more than one visit a day.
- Add upcoming appointments. Tick one as done and it becomes a logged visit.
- Keep a list of questions for your next visit, and date milestones like walking without a walker.

### Pre-surgery checklist

Set up the app before surgery and it helps you get ready. Enter your surgery date during setup, even if it’s weeks away.

- **Before surgery:** the header counts down (“10 days to surgery”), and a card on the Today tab shows your progress and the next item. The checklist sits at the top of the Care tab.
- **After surgery:** the checklist folds into a **Pre-surgery checklist** card on the Care tab, below Questions. Tap its title to open it.
- **Five groups, each with a suggested timing:** Buy or borrow, Set up your home, Line up help, Medical and paperwork, and Bag and day before.
- **Knee or hip:** the starter list matches the procedure you chose. Knee adds a CPM machine if your surgeon orders one; hip adds a hip kit and asking about hip precautions.
- **Make it yours:** tick items off, add your own to any group, tap **Remove items** to delete ones you don’t need, or **Restore starter list** to bring them back.

The starter list comes from hospital prep guides and tips from people who’ve been through it. Your surgeon’s instructions come first, especially on medicines, eating and drinking before surgery.

### The PDF report

On the Progress tab, open **PDF for your therapist** to download a report. It shows completion by day and by Monday–Sunday week, CPM progress, flex at each visit, and a breakdown by exercise. Bring it to your visit or email it.

## Option 2: Put it in your own Claude account

The Claude version is the same app running as an artifact in your Claude account. It adds three things the web app can’t do: your log is saved to your account instead of one browser, Claude reads food labels, medicine labels and your PT sheet from photos, and you can optionally pull in Garmin sleep and steps.

### Step 1: Get the file from GitHub

1. Go to [github.com/H5SC/Joint-recovery](https://github.com/H5SC/Joint-recovery).
2. Click **index.html**, then click the download button (Download raw file) at the top right of the file view.
3. If you prefer, click the green **Code** button, then **Download ZIP**, and unzip it. You only need `index.html`.

Developers can clone it instead: `git clone https://github.com/H5SC/Joint-recovery.git`

### Step 2: Create the artifact in Claude

1. Open [claude.ai](https://claude.ai) on a computer or phone and start a new chat.
2. Attach `index.html` with the paperclip or + button.
3. Paste this message and send it:

```
Create an artifact from the attached index.html exactly as it is, without changing the code. Name it Joint Recovery. Turn on the capabilities it needs: a per-user database, user identity, file downloads, and image reading.
```

4. Claude creates the artifact and shows a card with its link. Open it and complete the Welcome setup the same way as the web app.

The artifact starts private to you. Find it again later in your Artifacts list, or pin it for quick access.

### Using photo reading

In the Claude version, a camera button appears beside food, medicines and exercises. Take a photo of a nutrition label, a prescription label or your PT home-program sheet, and Claude fills in the details for you to check. Each photo read uses some of your Claude plan’s usage. Always check what it read against the label.

### If someone shares their copy with you

If a friend shares a link to their Joint Recovery artifact, open it while signed in and choose **Duplicate** (or **Make your own**). Your copy starts private and empty of their log. Only accept links from people you trust.

## Optional: Sync Garmin sleep and steps

Garmin sync works only in the Claude version, and only if you have a Garmin watch and connect it through athletedata, a separate third-party service. Skip this section if you don’t use Garmin; everything else works without it.

1. In Claude, find and add the **athletedata connector from the connector directory**. Its own sign-up and any subscription it needs are between you and athletedata.
2. In athletedata, connect your Garmin account.
3. Back in Claude, ask it to turn on the athletedata connector for your Joint Recovery artifact, allowing only the Garmin sleep and daily summary tools:

```
Add the athletedata connector to my Joint Recovery artifact, with only the garmin_get_sleep and garmin_get_daily_summaries tools.
```

4. Open the app, go to the Health tab, and tap the Garmin sync button. It fills in sleep hours and steps from your surgery date forward.

No Garmin connector? On the Health tab you can also attach screenshots from the Garmin Connect app, and Claude reads the sleep and step numbers from them.

## Privacy, backups and troubleshooting

In the web app, everything you log stays in your phone’s browser. Nothing is sent to a server and there is no account. In the Claude version, your log is saved to your Claude account and only you can see it unless you share the artifact. Incision photos are kept on the device in both versions.

### Back up your log

In Settings, open **Backup** and download a backup file. Do this every week or so, and before you change phones, clear your browser, or delete the app. To move to a new phone or from the web app to Claude, open the app there and choose **Restore a backup file**.

Clearing your browser data or deleting the home screen icon can erase the web app’s log. A backup file is the only way to get it back.

### Common problems

| Problem | Fix |
| --- | --- |
| My log is empty | You opened a different browser, phone or a private tab. Open the same home screen icon, or restore a backup. |
| No beeps or spoken cues | Turn up your volume, turn off silent mode, and check **Beeps** and **Spoken cues** in Settings. |
| Medicine chimes don’t come | Chimes only play while the app is open on screen. Phones don’t allow web apps to alarm in the background. |
| The timer stops when the screen locks | Keep the app on screen during a set; your phone may pause web pages that are hidden. |
| A change to the app isn’t showing | Close the app fully and reopen it, so it loads the newest version. |
| Photo reading or Garmin buttons are missing | Those only appear in the Claude version (Option 2). |

Joint Recovery is free and is not a medical device. Ask your surgeon or therapist about anything that worries you.
