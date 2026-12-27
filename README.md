# SEC Aggregate Score Calculator (GitHub Pages wrapper)

This repository hosts a small page on GitHub Pages that shows the Google Apps Script
web app full screen. Visitors get a clean `github.io` (or custom domain) address, a
proper title, icon and link preview, and a loading screen, while all the logic stays
in Apps Script.

## Files

| File | What it does |
|---|---|
| `index.html` | The wrapper page. The only line you must edit is `APP_URL`. |
| `favicon.svg` | Tab icon. Replace with your own if you like. |
| `README.md` | This guide. |

## Setup (about 5 minutes)

1. **Get the web app URL.** In Apps Script, go to **Deploy > Manage deployments**,
   copy the **Web app URL** (it ends in `/exec`). Do not use the `/dev` URL.
2. **Paste it** into `index.html`, replacing
   `https://script.google.com/macros/s/PASTE_YOUR_DEPLOYMENT_ID/exec`.
3. **Commit** `index.html`, `favicon.svg` and `README.md` to the root of the repo.
4. **Turn on Pages.** On GitHub, go to **Settings > Pages**, set *Source* to
   **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute the site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.
6. Make the Apps Script changes below and redeploy (step 7).
7. **Redeploy without changing the URL:** **Deploy > Manage deployments > (pencil) Edit >
   Version: New version > Deploy**. Creating a *new deployment* instead gives a new
   URL and you would have to update `APP_URL` again.

Optional: add a custom domain under **Settings > Pages > Custom domain**.

## Apps Script changes (needed)

Ready-made copies with every change below already applied are in
`apps-script-updated/Frontend.js` and `apps-script-updated/Index.html`. Paste each
one over the file of the same name in the Apps Script editor. The details below
explain what changed.

The current code already allows embedding (`XFrameOptionsMode.ALLOWALL` in
`doGet`) and anonymous access, so the calculator will load in the wrapper as it is.
Two things misbehave inside a frame, though, and these changes fix them.

**Why:** when a calculation or email hits maintenance mode, `Index.html` runs
`window.top.location.href = scriptUrl`. Inside the wrapper, the browser blocks that
(a frame cannot move the top page without a click), so the user is left on the
"Calculating scores..." spinner forever. If it does get through, it throws the
visitor off your GitHub page onto the raw `script.google.com` address.

### 1. `Frontend.js`, inside `doGet(e)`

Add one line next to the other `template.` lines (for example right after
`template.appStatus = appStatus;`):

```js
  // True when loaded from the GitHub Pages wrapper (it adds ?embed=1)
  template.embedded = !!(e && e.parameter && e.parameter.embed === '1');
```

### 2. `Index.html`, at the top of the main `<script>` block

Right after `<script>` (line ~1093, before `const rawGradeMap = ...`), add:

```js
    // --- GitHub Pages wrapper support ---
    const IS_EMBEDDED = <?!= JSON.stringify(!!embedded) ?>;
    const SCRIPT_URL = "<?= scriptUrl ?>";

    // Reload the app: inside the wrapper, ask the wrapper to reload its frame;
    // on the plain script.google.com URL, behave as before.
    function reloadApp() {
      if (IS_EMBEDDED) {
        window.top.postMessage({ type: 'sec-calc-reload' }, '*');
      } else {
        window.top.location.href = SCRIPT_URL;
      }
    }

    // Tell the wrapper the calculator has finished drawing, so it hides its loader.
    if (IS_EMBEDDED) {
      window.addEventListener('load', function () {
        window.top.postMessage({ type: 'sec-calc-ready' }, '*');
      });
    }
```

### 3. `Index.html`, replace the two redirects

There are two places (the score calculation success handler and the email success
handler) with:

```js
             window.top.location.href = "<?= scriptUrl ?>";
```

Change both to:

```js
             reloadApp();
```

### 4. `Index.html`, fix the two source links (recommended)

The MOE and SEAB links use the URL itself as the `target`. Change both to open
in a new tab cleanly:

```html
<a href="https://www.moe.gov.sg/post-secondary/admissions/pse" target="_blank" rel="noopener">MOE</a>
<a href="https://www.seab.gov.sg/secondary-education-certificate-sec/syllabus-for-school-candidates/" target="_blank" rel="noopener">SEAB</a>
```

Keep `<base target="_top">` as it is. The only other links are `mailto:` links,
which work fine in the frame.

None of these changes affect people who open the `script.google.com` URL directly:
`embedded` is false there, so everything works exactly as today.

## What works as is

- **Print as PDF** (`window.print()`) prints the calculator frame with its existing
  `@media print` styles, not the wrapper.
- **Email results**, **sample bubble**, visit and click counters all run through
  `google.script.run`, which works inside the frame. Visits are counted once per load,
  same as now.
- **Maintenance page** shows inside the wrapper (it also has `ALLOWALL`).
- **Mobile:** the frame fills the screen using `100dvh`, and the calculator keeps its
  own viewport and touch CSS.

## Troubleshooting

- **Blank page or endless loader:** check `APP_URL` ends in `/exec`, and that the
  deployment's *Who has access* is **Anyone**. After 15 seconds the wrapper offers an
  "Open the calculator directly" button for networks that block embedded Google pages.
- **Old version showing:** you probably created a new deployment instead of editing
  the existing one (see setup step 7), or GitHub Pages is still building (check the
  **Actions** tab).
