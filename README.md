# North Coast vineyard pest lookup (standalone)

A self-contained website: no server, no database, no logins, no monthly cost.
Anyone can use it in a phone or computer browser. No Claude account is needed.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The public tool: identify questions, pest index, finds map, photo library |
| `admin.html` | Your editing page for adding finds, changing status and adding library photos. It isn't linked anywhere public, holds no passwords and can't change the live site by itself. |
| `data/finds.js` | The finds shown on the map. admin.html writes this file. |
| `data/library.js` | The list of reference-library photos. admin.html writes this file. Photos with `"src": "ucce-napa"` come from the UCCE Napa virus photo dataset (CC BY 4.0) and must keep their credit line. |
| `photos/` | Library photos, with location data already removed by admin.html |
| `fonts/` | Fonts, kept local so the page loads nothing from other sites |

## Put it online free with GitHub Pages (one time, about 15 minutes)

1. Create a free account at github.com.
2. Click **New repository**. Name it `pest-lookup`, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file**, then drag in everything in this folder, including the `data`, `photos` and `fonts` folders. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Branch," choose `main` and `/ (root)`, then click **Save**.
5. After a minute or two the tool is live at `https://YOUR-USERNAME.github.io/pest-lookup/`.
6. In WordPress, point the "Pest lookup" menu link and the blog post at that address.

Optional: to use an address like `lookup.sonomacountypcd.org`, add a CNAME DNS record for `lookup` pointing to `YOUR-USERNAME.github.io` in your WordPress.com domain settings. Then enter `lookup.sonomacountypcd.org` under **Settings → Pages → Custom domain** on GitHub.

## Adding finds (each time reports come in)

1. Open `https://YOUR-USERNAME.github.io/pest-lookup/admin.html`. It loads the current finds.
2. On **Finds map**, choose the pest, status and month, then tap **Pick the square mile on the map**. If you attach the grower's photo, its GPS places the cell automatically. Only the square-mile cell is saved, never the exact spot.
3. To add the photo to the reference library, tick the library box (only with the grower's OK). The photo downloads as a `.jpg` with its location data removed.
4. When you're done, click **Download finds.js**, and **Download library.js** if you added or removed photos.
5. On GitHub, open the `data` folder, click **Add file → Upload files**, drop in the downloaded `.js` files, and commit. Upload any new photos to the `photos` folder the same way.
6. The public site updates within a few minutes.

If you close admin.html before publishing, it offers to restore your unsaved changes next time on the same computer and browser.

**Removing a find or photo:** remove it in admin.html, download the files again and upload them. For a photo, also delete its `.jpg` from the `photos` folder on GitHub.

## Map rules

- Finds show by one-square-mile cell, color-coded by pest. The color gets darker as verified and confirmed finds add up.
- Dashed outline means suspected, solid means verified by a lab or expert, and double means confirmed by the Ag Commissioner.
- Suspected finds older than five years drop off the map. Verified and confirmed finds stay on it.
- Regulated pests (glassy-winged sharpshooter, spotted lanternfly, European grapevine moth) are reported straight to the Ag Commissioner. One goes on the map only after the Commissioner confirms it, so neighbors know where eradication work is under way. admin.html accepts a regulated pest only with the status Confirmed, and never adds its photos to the library.

## Notes

- Matching uses the grower's answers, not photo analysis, so it costs nothing to run. Photo-based AI identification would need a paid service and a small server.
- Lab results, grower names and exact locations never go into these files. Keep them in your email and form responses.
