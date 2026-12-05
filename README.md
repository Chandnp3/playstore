# Marchent Payment Speaker — Play Store privacy policy & notes

This folder holds the public privacy policy required by Google Play.

```
playstore/
  index.html   privacy policy (English + नेपाली) — publish this page
  README.md    this file
```

## 1. Before publishing: replace the placeholder

`index.html` contains `REPLACE_WITH_YOUR_EMAIL` in **two** places (English and
Nepali contact sections). Replace both with an address you actually monitor —
Google Play reviewers and users will use it.

## 2. Get a public URL

Play Console requires a working, publicly reachable URL (no PDF, no login).
GitHub Pages is the quickest option:

```bash
git add playstore/index.html
git commit -m "Add Play Store privacy policy"
git push
```

Then on GitHub: **Settings → Pages → Source: Deploy from a branch → Branch:
`main`, Folder: `/ (root)`** → Save.

The page goes live at:

```
https://<your-github-username>.github.io/<repo-name>/playstore/
```

Open it in a private browser window to confirm it loads without signing in.

> `app-ads.txt` in the repo root must be served from the **domain root** for
> AdMob verification, so use a user/org Pages site (`<user>.github.io`) rather
> than a project subpath if you rely on it.

## 3. Paste into Play Console

**App content → Privacy policy**
- Enter the URL from step 2.

**App content → Data safety**
The policy matches the app's actual behaviour; answer consistently:
- Does your app collect or share any required user data types? → **No** for SMS
  content and payment history (on-device only, never transmitted).
- Data collected/shared by third parties: **Advertising ID**, collected by
  Google AdMob for advertising → declare it under *Device or other IDs*, shared
  with Google, for *Advertising or marketing*, and mark it **not** user-deletable
  but **resettable** via Android settings.
- Data encrypted in transit: **Yes** (AdMob uses HTTPS).
- Users can request data deletion: history is cleared in-app or by uninstalling.

**App content → Permissions declaration (SMS)**
`RECEIVE_SMS` / `READ_SMS` are restricted permissions. The declaration must name
the core function ("announce merchant payment SMS aloud") and describe the
on-device-only processing. Approval is not guaranteed; if it is rejected, the
fallback is to ship without the SMS permission.

## 4. Keep the policy in sync

Update `index.html` (and the effective date) whenever the app starts sending data
off-device, adds analytics/crash reporting, or adds a new ad network or SDK.
