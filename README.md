# Wine Cellar Mapper

A mobile-ready web app for mapping, searching, and tracking your wine collection across one or more wine fridges.

## How to Build Your Own Version

### 1. Gather Your Info
* **Your fridge(s):** Make/model, total bottle capacity, number of shelves/racks, and whether any shelves are pull-out vs. stacked bulk shelves. *(Optional: include secondary fridges, a wine closet, or seasonal overflow.)*
* **Your rules:** Any bottles you want held untouched long-term, whites vs. reds zones, or odd-sized bottles (magnums, half-bottles, Burgundy/Champagne shapes).
* **Your inventory:** A spreadsheet/CSV, a pasted list, or photos of your shelves/labels.

### 2. Generate Your Custom App
Open a new chat with Gemini (or another AI) and upload a copy of `index.html` from this repo along with your inventory, then paste this prompt:

> Use the attached `index.html` as a design template to build my own mobile-ready Wine Cellar Mapper web app. Keep the dark theme, fixed bottom navigation, global search with glowing highlight badges, shelf/slot grids, slide-up detail modal with live `− Pour / + Restock` buttons saved in `localStorage`, and CSV export. Replace the wine data and storage layout with mine below:
> - **Primary Fridge:** [Make/Model, capacity, # of shelves, temperature]
> - **Secondary Fridge / Overflow:** [Make/Model & capacity, or 'None']
> - **Special Rules:** [e.g., long-term hold shelf, ready-to-drink staging zone]
> - **My Inventory:** [Attach CSV, paste list, or upload photos]

Save the generated file and rename it to **`index.html`**.

### 3. Host It Free on GitHub Pages
1. Create a free account at [github.com](https://github.com), click **+ -> New repository**, name it `wine-cellar`, leave it **Public**, and click **Create repository**.
2. Click **Add file -> Upload files**, drop in your `index.html`, and click **Commit changes**.
3. *(Optional, to make it fully installable as a phone app with an icon):*
   * Upload a square **`icon-192.png`** image to the repo.
   * Create **`sw.js`** containing:
     ```javascript
     self.addEventListener('fetch', (event) => {
       event.respondWith(fetch(event.request));
     });
     ```
   * Create **`manifest.json`** containing:
     ```json
     {
       "name": "Wine Cellar Mapper",
       "short_name": "Wine Cellar",
       "start_url": "./",
       "display": "standalone",
       "background_color": "#0f0d0c",
       "theme_color": "#722f37",
       "icons": [{ "src": "icon-192.png", "sizes": "192x192", "type": "image/png" }]
     }
     ```
   * In `index.html`, make sure `<link rel="manifest" href="manifest.json">` is inside `<head>` and this snippet is right before `</body>`:
     ```html
     <script>
       if ('serviceWorker' in navigator) {
         navigator.serviceWorker.register('./sw.js');
       }
     </script>
     ```
4. Go to **Settings -> Pages**, set **Branch** to **`main`** (folder `/ (root)`), and click **Save**. Wait 1–2 minutes for your live `https://<username>.github.io/wine-cellar/` link to appear.

### 4. Install on Your Phone
* **Android (Chrome):** Open your `github.io` link, tap **⋮ -> Install app** (or **Add to Home screen**).
* **iPhone (Safari):** Open your `github.io` link, tap the **Share** icon -> **Add to Home Screen**.

## Good to Know
* Your `− Pour` / `+ Restock` changes save **locally on your own phone** (`localStorage`)—nobody else visiting your link can alter your counts.
* A **Public** GitHub repo lets anyone with the URL view your list, though nobody can edit it. Use **Export CSV** occasionally to back up your updated counts.
