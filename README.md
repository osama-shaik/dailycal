# DailyCal — Android installable calorie tracker

## What is included
- Food search with South Indian staples, Andhra/Telangana-style curries, vegetables, fruit, eggs and meat.
- Portion multiplier and estimated calorie calculation.
- Manual calorie entries for packaged foods or custom recipes.
- Daily log with a **Save for today** action.
- Up to 30 calendar days of saved records, average/high/low intake and a simple trend chart.
- Optional maintenance-calorie-based energy-balance estimate.
- Local backup export/import. Data stays in this browser on this device.

## Install on Android
This is a Progressive Web App (PWA). Android Chrome requires it to be served from a secure HTTPS address (or localhost) before it can offer installation. It cannot be installed as a PWA by opening `index.html` directly from the Downloads folder.

1. Upload the contents of this folder to a static HTTPS host. A simple option is GitHub Pages or Netlify.
2. Open the resulting HTTPS website in **Chrome on your Android phone**.
3. Open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen**.
4. Launch DailyCal from the new home-screen icon. After the first successful load, the app shell is cached for offline use.

You can also test it on a computer with a local static server, then open the same HTTPS deployment on your phone.

## Important notes
- All food values are approximate typical portions, not laboratory measurements. Curries vary greatly with oil, ghee, nuts, coconut and recipe.
- The app does not prescribe a safe calorie target. Choose a target appropriate to your needs; very low-calorie diets should not be started without medical guidance.
- Weight change is not guaranteed. The projection uses a simplified 7,700 kcal/kg approximation and is only a rough illustration.
- Data is stored in browser local storage. Export a backup before clearing browser data, switching browsers or changing phones. The app does not sync between devices.
- The current database is a starter database. Use manual entries for exact package labels or recipe-calculated values.
