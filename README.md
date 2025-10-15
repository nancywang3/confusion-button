# Confusion Button

A minimal Firebase Realtime Database demo with:
- `index.html` — the button that logs clicks to Realtime Database
- `dashboard.html` — a lightweight dashboard that reads from the DB and plots recent clicks

## 1) Paste your Firebase config
Open both files and replace the `firebaseConfig` object with the one from your Firebase Web app:
```js
const firebaseConfig = { ... };
```

**Tip:** Use the `databaseURL` exactly as shown by Firebase (likely `https://<project>-default-rtdb.<region>.firebasedatabase.app`).

## 2) Optional: Database Rules (copy/paste in Firebase Console → Realtime Database → Rules)
```json
{
  "rules": {
    "clicks": {
      ".read": true,
      "$pushId": {
        ".write": "!data.exists() && newData.exists()",
        ".validate": "newData.hasOnly(['timestamp']) && newData.child('timestamp').isNumber() && newData.child('timestamp').val() <= now"
      }
    }
  }
}
```
This allows public *create-only* writes of a `{
  "timestamp": ServerValue.TIMESTAMP
}` record, blocks edits/deletes, and disallows future timestamps.

## 3) Local test (optional)
From this folder run a tiny web server and visit http://localhost:8000:
```bash
python3 -m http.server 8000
```

- Click on the button at `/` — check the `clicks/` branch in Realtime Database to see entries.
- Open `/dashboard.html` to see the chart update.

## 4) Deploy to GitHub Pages
1. Create a **public** GitHub repo (e.g., `confusion-button`).
2. Put **both files** (`index.html`, `dashboard.html`) and this `README.md` in the repo root. Commit & push.
3. In the repo: **Settings → Pages → Build and deployment**  
   - **Source:** *Deploy from a branch*  
   - **Branch:** `main` and **Folder:** `/ (root)`  
   - Save; wait for the Pages URL to appear at the top.
4. Your URLs will look like:
   - Button: `https://<your-username>.github.io/confusion-button/`
   - Dashboard: `https://<your-username>.github.io/confusion-button/dashboard.html`

## 5) Troubleshooting
- **databaseURL mismatch** → Ensure the domain ends with `firebasedatabase.app` (not `firebaseio.com`) if your console shows that.
- **Rules not applied** → Click **Publish** after editing rules.
- **CORS / HTTPS** → GitHub Pages uses HTTPS; Firebase web SDK is fine with that.
- **Clock issues** → The sample uses `ServerValue.TIMESTAMP`. If you switch to client time, sync your system clock.

---

Happy clicking!
