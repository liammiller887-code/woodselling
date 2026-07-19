# Deploying the Estimate Calculator

The whole app is **one file — `index.html`** — with no build step, no database and no
external dependencies. This project folder *is* the deployment-ready folder: publish it
as-is on any static host and the app works from a normal website URL on phones and
computers.

## Option 1 (easiest): Netlify Drop

1. Go to **https://app.netlify.com/drop** (create a free Netlify account if asked).
2. Drag this whole project folder from your computer onto the drop area in the browser.
3. Netlify uploads it and gives you a live URL within seconds, something like
   `https://random-name-123.netlify.app`.
4. Open that URL on each phone/computer and bookmark it (on a phone, use
   *Share → Add to Home Screen* so it opens like an app).
5. Optional: in Netlify → *Site configuration → Change site name* to get a nicer URL,
   e.g. `https://esh-estimates.netlify.app`.

**To update the site later:** open your site in Netlify → *Deploys* tab → drag the
folder in again. The URL stays the same.

## Option 2: GitHub Pages

1. Push this repository to GitHub (the `index.html` must be in the repository root —
   it already is).
2. On GitHub: *Settings → Pages → Source: Deploy from a branch*, pick your branch and
   `/ (root)`, then save.
3. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

## Option 3: Cloudflare Pages

1. Go to **https://pages.cloudflare.com** and sign in.
2. Either connect the GitHub repository, or use *Upload assets* and upload this folder.
3. Framework preset: **None**. Build command: leave empty. Output directory: `/`.
4. Your app is live at `https://<project>.pages.dev`.

## Important: each device stores its own data

The website only *delivers* the app. All settings, material prices and estimates are
saved in the **browser storage of each individual device** — nothing syncs between
devices and nothing is stored on the server yet.

That means you, your dad and your brother will each have your own separate data. To
move data around, use the buttons in the app:

- **Export Backup / Import Backup** (Dashboard or *Export / import* screen) — moves
  *everything* (settings, prices, presets and all estimates) from one device to another.
  Import **replaces** the data on the receiving device.
- **Export This Estimate / Import Estimate** — moves a single job between devices.
  Import **adds** the estimate without touching anything else (it is renumbered
  automatically if the number is already in use).

Send the exported `.json` files by email, WhatsApp or a shared drive.

Also export a backup regularly on any device that holds important estimates —
clearing the browser's site data would erase that device's copy.

## Local testing (optional)

To try it from a web server on your own machine rather than double-clicking the file:

```
cd <this folder>
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
