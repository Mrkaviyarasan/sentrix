SENTRIX CYBER SECURITY — WEBSITE (v2)
=====================================

FILES
  index.html        The full website (all pages: home, 9 service pages, privacy, terms)
  404.html          Same site, shown for wrong links
  assets/           Logo (normal + white), favicon, app icon, social share image
  robots.txt        Search engine rules
  sitemap.xml       Sitemap for Google

STEP 1 — FILL YOUR DETAILS (5 minutes)
  Open index.html in any text editor (Notepad / VS Code).
  Search for "SITE SETTINGS" (near the bottom) and change:
    phone, phoneRaw, whatsapp, email, address, hours, social links
  Then search for "yourdomain.com" and replace it everywhere with your real domain
  (in index.html, robots.txt and sitemap.xml).

STEP 2 — MAKE THE CONTACT FORM DELIVER TO YOUR INBOX
  1. Go to https://formspree.io and create a free account.
  2. Create a new form with your company email. Copy the form URL
     (looks like https://formspree.io/f/abcdwxyz).
  3. Paste it into formEndpoint inside SITE SETTINGS.
  Without this, the form opens the visitor's email app instead.

STEP 3 — PUT IT LIVE (pick one)
  A) Netlify (free, easiest): go to https://app.netlify.com/drop and
     drag this whole folder onto the page. Then add your domain in
     Site settings > Domain management.
  B) cPanel / Hostinger / GoDaddy hosting: open File Manager > public_html,
     upload everything in this folder (keep the assets folder as it is).
  C) Vercel or GitHub Pages: upload the folder as a repository and deploy.

STEP 4 — AFTER GOING LIVE
  - Turn on HTTPS / SSL in your hosting panel (usually one click).
  - Add the site to Google Search Console and submit sitemap.xml.
  - Have your legal advisor review the Privacy Policy and Terms of Use text.

PAGE LINKS (share these directly)
  yourdomain.com/#services        Services section
  yourdomain.com/#svc-vapt        VAPT / Red Teaming page
  yourdomain.com/#svc-soc         SOC page
  yourdomain.com/#contact         Contact form
  (other service pages: #svc-cloud-security, #svc-managed-security,
   #svc-ot-security, #svc-grc, #svc-iam, #svc-compliance, #svc-data-security)
