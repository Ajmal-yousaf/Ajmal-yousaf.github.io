# Daily Schedule

A mobile-first web app (installable as an Android app) for preparing, editing and sharing the **daily B2 team schedule**. Create the schedule on your phone in a few minutes, then download or share it as a PDF or an image that follows the existing B2 schedule layout.

## Features

- **Home dashboard**: today's counts, who is on leave, and ready-made cards for tomorrow's and today's schedule
- **Assignment groups**: enter shared details once (time, drop off, pick up, project engineer, supervisor, technicians, vehicle, notes) and add several projects under one group
- **Smart merging**: matching neighbouring cells merge automatically in the preview, PDF and image (time merges only when the drop off also matches)
- **+ Next project, same team**: copies a group's details and leaves the project empty, for quick entry
- **One schedule per date**: no duplicate drafts; opening an existing date opens that schedule
- **Leave handling**: choose an employee from a dropdown and set **Annual Leave** or **Leave**; both appear in one blue row at the bottom of the schedule
- **Checks before sharing**: warnings for staff or vehicles used twice at the same time, people on leave, duplicate projects and missing details
- **Copy last schedule**: duplicate any previous schedule to a new date and change only what differs
- **Master data**: manage Projects, Staff, Vehicles and Leave (search, add, edit, delete)
- **History**: search by date, edit, duplicate or delete schedules
- **Export on the phone**: A4 landscape **PDF** and **PNG image** are created on the device, downloaded to the phone or shared straight to WhatsApp (no Google Drive sign-in)
- **Fast loading**: the app opens instantly from the phone's saved copy and updates in the background

## How it works

| Part | Technology | Purpose |
|---|---|---|
| App screens | HTML, CSS, JavaScript (this repository, hosted on GitHub Pages) | The Daily Schedule interface (PWA) |
| Backend / API | Google Apps Script (`Code.gs`) | Reads and writes data, caching, write locking |
| Database | Google Sheets | Projects, Employees, Vehicles, Schedules, Leave, Settings, Activity log |
| Android app | PWABuilder (Trusted Web Activity) | Installable APK built from the GitHub Pages site |

```
Phone (PWA / APK)  <->  Google Apps Script web app (JSON API)  <->  Google Sheet
        |
        +-- creates PDF and image locally (html2canvas + jsPDF)
```

## Repository files

```
index.html          The whole app (screens, styling, logic)
manifest.json       PWA settings: name, colours, icons
service-worker.js   Saves the app screens on the phone for fast, offline-friendly opening
icon-192.png        App icon
icon-512.png        App icon (large)
.nojekyll           Lets GitHub Pages serve every file
backend/Code.gs     (optional copy) Google Apps Script backend, for reference
```

## Setup

### 1. Backend (Google Sheet and Apps Script)

1. Create a new Google Sheet, for example "Daily Schedule DB".
2. Open **Extensions > Apps Script**, paste the contents of `Code.gs` and save.
3. Select the `setup` function and click **Run**. Approve the permissions. This creates all tabs, a "Team Schedules" Drive folder and sample data.
4. Choose **Deploy > New deployment > Web app**, then set **Execute as: Me** and **Who has access: Anyone**.
5. Copy the web app URL (it ends in `/exec`).

### 2. App screens (GitHub Pages)

1. Create a **public** repository named `yourusername.github.io`.
2. In `index.html`, replace `PASTE_YOUR_APPS_SCRIPT_EXEC_URL_HERE` with your `/exec` URL (keep the quotes).
3. Upload all files in this repository, then go to **Settings > Pages** and select **Deploy from a branch > main > / (root)**.
4. Open `https://yourusername.github.io` in Chrome.

### 3. Android app (APK)

1. Go to [pwabuilder.com](https://www.pwabuilder.com), enter your GitHub Pages address and click **Start**.
2. Choose **Package for stores > Android > Generate package**, with the app name **Daily Schedule**.
3. Download the zip, install the `.apk` on phones, and keep the signing key file safe.
4. To hide the address bar, upload the provided `assetlinks.json` to a `.well-known` folder in this repository.

## Updating

- **Backend change** (`Code.gs`): paste the new code, then **Deploy > Manage deployments > Edit > New version > Deploy**.
- **Screen change** (`index.html`): upload the new file to GitHub (keep your `/exec` URL in it). Phones update the next time the app is opened.
- The APK only needs rebuilding if the app name, icon or site address changes.

## Using the app

1. On the home page, tap **Create tomorrow** (or **New schedule** for any date).
2. Add an assignment group: time, projects, people, vehicle, notes. Use **+ Next project, same team** when only the project changes.
3. Add anyone on leave and choose the leave type.
4. Review the **Checks** and the **Preview**.
5. Tap **Save and export**, then **Download PDF**, **Download image** or **Share**.

## Troubleshooting

| Problem | Fix |
|---|---|
| App stays on "Loading" or shows an error | Check the `/exec` URL in `index.html`, and that the deployment is **Execute as: Me** and **Anyone** |
| Changes to `Code.gs` have no effect | Create a **New version** under Manage deployments |
| Old screens still showing | Close and reopen the app once or twice (the phone keeps a saved copy) |
| PDF or image will not download | Check the internet connection (the export tools load on first use) and the phone's Downloads permission |
| Share button says sharing is unsupported | Use **Download** and attach the file in WhatsApp |

## Notes and limitations

- **Open access:** anyone with the app's web address can view and edit all data. Share the link only with your team. To restrict access, set `OPEN_ACCESS = false` in `Code.gs` and manage the `USERS` tab (requires a different deployment setup).
- **Editing the same date:** if two people save the same date at the same time, the last save wins.
- **Capacity:** designed for a small team. Google Apps Script has daily usage quotas.
- **Do not commit your `/exec` URL to a public repository if you want to keep the data private**, since the URL is the access key to the data.

## License

Internal company tool. All rights reserved.
