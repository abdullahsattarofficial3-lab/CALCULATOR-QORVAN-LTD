BLUECALC WEBSITE - SETUP BEFORE PUBLISHING

FILES
- index.html                  Home page
- privacy-policy.html         Google Play privacy policy page
- terms.html                  Terms and conditions
- how-to-use.html             User guide
- scientific-calculator.html  Scientific calculator feature guide
- clear-cache.html            Cache and troubleshooting guide
- assets/style.css            Responsive blue/white styling
- assets/main.js              Mobile navigation

IMPORTANT: CUSTOMISE THESE ITEMS BEFORE DEPLOYMENT
1. Replace every occurrence of "BlueCalc" with your actual app name, if different.
2. Replace SUPPORT_EMAIL in all HTML files with a real support email address.
3. Replace [YOUR DEVELOPER OR COMPANY NAME] with the actual publisher/developer name.
4. Confirm every scientific function listed is actually available in the released app.
5. Confirm the app really does not use advertising, analytics, crash-reporting or other data-collecting SDKs.
   If any SDK collects/transmits data, update the Privacy Policy and Google Play Data safety answers.
6. Confirm the publisher's correct jurisdiction in Terms & Conditions.
7. Set the Last updated date to the date you actually approve/publish the policy.

VERCEL DEPLOYMENT
Option A (Dashboard):
- Sign in to https://vercel.com/
- Add New -> Project -> upload/import this project folder via a Git repository.
- Select Other as the framework preset if asked.
- Leave build command and output directory empty/default for this static HTML site.
- Deploy.
- Open the generated domain and check every page.

Option B (Git):
- Upload the contents of this folder to a GitHub repository.
- In Vercel, import that repository and deploy as a static site.

GOOGLE PLAY CONSOLE
After deployment, use this public URL as the Privacy Policy URL:
https://YOUR-VERCEL-DOMAIN/privacy-policy.html

This folder is a static website; it does not contain an app binary, backend, database or analytics code.
