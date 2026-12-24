# Sunday Picks

A family NFL pick 'em for five players. You pick the straight-up winner of each game, with no spread. Each week has one winner, who gets a point, and the most points after Week 18 wins the season.

- **Schedule and live scores** come from ESPN's public scoreboard feed, fetched by the page itself. During games it refreshes every minute; otherwise every 10 minutes.
- **Picks, names and locks** are saved in Firebase Firestore, so every phone sees the same data live.
- **Weeks end Monday night** (Eastern). From Week 12 a pick week is the NFL's own week: Wednesday-to-Saturday games count toward the Sunday after them. From Week 13, Thursday games are skipped unless they fall on Thanksgiving, Christmas Eve, Christmas or New Year's Day. Weeks 6–11 skipped Thursday games, and Weeks 1–5 ran Sunday through the next Thursday. From Week 6, ties go to the Monday night total, then Sunday night's.

## Set up

1. **Create a Firebase project.** In the [Firebase console](https://console.firebase.google.com), create a project (Analytics isn't needed). Then:
   - Go to **Build → Firestore Database → Create database**, choose production mode, and pick a US location.
   - Go to **Project settings → Your apps → Web** to register a web app.
   - Copy the `firebaseConfig` values into `config.js`.
2. **Set the security rules.** In **Firestore → Rules**, paste the contents of `firestore.rules` and click **Publish**.
3. **Copy existing picks** (optional). Put the exported `config/`, `picks/` and `locks/` folders in `./export`, then run:

   ```bash
   npm install
   npm run migrate -- ./export
   ```

   The script never overwrites a document that already exists in Firestore.
4. **Host it.** Push this folder to GitHub, then turn on **Settings → Pages → Deploy from branch → main / root**. Any static host works; there is no build step.

## Run locally

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080. The page is ES modules, so it needs to be served over http rather than opened as a file.

Before pushing, run `npm test` for the scoring rules, then `npm run stamp` so browsers pick up the new `app.js`, `styles.css` and modules instead of a cached copy.

## Files

| File | What it does |
|---|---|
| `index.html` | The page itself: top bar, tabs and dialogs |
| `app.js` | The app: picks, all-picks grid, standings, family, alerts, TV mode |
| `styles.css` | All of the styling |
| `scoring.js` | How a week is ranked: correct picks, then the tiebreakers (tested by `npm test`) |
| `espn.js` | Fetches ESPN weeks and regroups them into Sunday-to-Saturday pick weeks |
| `config.js` | Firebase web settings |
| `firestore.rules` | Who can write what (anyone with the link; no deletes) |
| `scripts/migrate.mjs` | One-time import of picks from the claude.ai version |
