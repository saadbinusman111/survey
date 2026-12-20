# Mind & Behavior Project — Survey

A mobile-first web survey built with React, Tailwind CSS, and Chart.js. It runs as a single `index.html` file, so you can deploy it to Vercel, Netlify, or GitHub Pages with no build step.

## Features

- Gate screen that accepts only `@umt.edu.pk` emails (case-insensitive).
- Duplicate-submission prevention per email using localStorage.
- 20 questions across 4 sections with Next/Back navigation and required validation.
- Thank-you confirmation screen.
- Password-protected results dashboard (`umt2026`) with 4 charts and CSV export.

## Run locally

Open `index.html` in any browser. Or serve it:

```bash
npx serve .
```

## Connect to a free Google Sheet (central collection)

By default responses are stored in each visitor's browser (localStorage). To collect all 20 responses in one Google Sheet:

1. Create a new Google Sheet.
2. In the sheet, open Extensions > Apps Script.
3. Replace the default code with:

```js
function doGet(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const rows = sheet.getDataRange().getValues();
  const out = [];
  for (let i = 1; i < rows.length; i++) {
    const r = rows[i];
    const rec = { email: r[0], timestamp: r[1], answers: {} };
    for (let j = 0; j < 20; j++) rec.answers["Q" + (j + 1)] = r[2 + j] || "";
    out.push(rec);
  }
  return ContentService.createTextOutput(JSON.stringify(out))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = JSON.parse(e.postData.contents);
  if (data.action === "delete") {
    const rows = sheet.getDataRange().getValues();
    for (let i = rows.length - 1; i >= 1; i--) {
      if (String(rows[i][0]).toLowerCase() === String(data.email).toLowerCase()) sheet.deleteRow(i + 1);
    }
    return ContentService.createTextOutput(JSON.stringify({ ok: true })).setMimeType(ContentService.MimeType.JSON);
  }
  if (data.action === "clear") {
    const last = sheet.getLastRow();
    if (last > 1) sheet.deleteRows(2, last - 1);
    return ContentService.createTextOutput(JSON.stringify({ ok: true })).setMimeType(ContentService.MimeType.JSON);
  }
  const row = [data.email, data.timestamp];
  for (let i = 1; i <= 20; i++) row.push(data.answers["Q" + i] || "");
  sheet.appendRow(row);
  return ContentService.createTextOutput(JSON.stringify({ ok: true }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Add a header row in the sheet: Email, Timestamp, Q1 ... Q20.
5. Click Deploy > New deployment > type Web app.
   - Execute as: Me
   - Who has access: Anyone
6. Copy the Web app URL.
7. In `index.html`, set:

```js
const SHEET_WEB_APP_URL = "PASTE_YOUR_URL_HERE";
```

8. Redeploy the site.

## Deploy for free

### Vercel
1. Push the folder to GitHub.
2. Go to vercel.com, import the repo, deploy (no build settings needed).
3. Share the generated link.

### Netlify
1. Drag and drop the folder onto app.netlify.com/drop, or connect the GitHub repo.
2. Share the generated link.

### GitHub Pages
1. Push to a GitHub repo.
2. Settings > Pages > Source: main branch / root.
3. Share `https://<user>.github.io/<repo>/`.

## Results access

Open the site, click "View Results (admin)", enter passcode `umt2026`.
