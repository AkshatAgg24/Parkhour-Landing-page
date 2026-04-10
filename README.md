# ParkHour — Pre-Launch Landing Page

## Deploy to Netlify (Step by Step)

### Option A: Drag & Drop (fastest, no GitHub needed)

1. Open terminal in this folder and run:
   ```
   npm install
   npm run build
   ```
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
3. Drag the `dist` folder onto the page
4. Your site is live! Netlify gives you a URL like `random-name.netlify.app`
5. To set a custom domain, go to **Site settings → Domain management → Add custom domain**

### Option B: GitHub + Netlify (auto-deploys on every push)

1. Push this folder to a GitHub repo:
   ```
   git init
   git add .
   git commit -m "ParkHour landing page"
   git remote add origin https://github.com/YOUR_USERNAME/parkhour.git
   git push -u origin main
   ```
2. Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import from Git**
3. Select your repo
4. Netlify auto-detects the settings from `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click **Deploy site**
6. Every future `git push` will auto-deploy

### Connect Google Sheets

1. Create a Google Sheet with headers: `Name | Email | Phone | Role | Locality | Timestamp`
2. Go to **Extensions → Apps Script**
3. Paste:
   ```javascript
   function doPost(e) {
     var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
     var data = JSON.parse(e.postData.contents);
     sheet.appendRow([
       data.name,
       data.email,
       data.phone,
       data.role,
       data.locality,
       new Date().toLocaleString("en-IN", { timeZone: "Asia/Kolkata" })
     ]);
     return ContentService
       .createTextOutput(JSON.stringify({ status: "ok" }))
       .setMimeType(ContentService.MimeType.JSON);
   }
   ```
4. Click **Deploy → New deployment** → Type: Web app → Execute as: Me → Access: Anyone
5. Copy the URL
6. Open `src/ParkHourLanding.jsx`, replace `YOUR_GOOGLE_APPS_SCRIPT_URL_HERE` with your URL
7. Rebuild and redeploy

### Custom Domain

In Netlify dashboard: **Site settings → Domain management → Add custom domain**
- Add your domain (e.g. `parkhour.in`)
- Update your domain's DNS to point to Netlify (they'll show you the exact records)
- Netlify handles SSL automatically
