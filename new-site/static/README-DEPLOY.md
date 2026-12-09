# Deploy Digital Theory (static site)

This folder is the whole site. Every page is a plain index.html in its own folder. No build step.

Before you deploy, in each index.html head add your Google Search Console tag once:
  <meta name="google-site-verification" content="YOUR_TOKEN">
(Quick way: search and replace `<meta name="theme-color"` with the tag followed by `<meta name="theme-color"`.)
Or verify by DNS in Search Console and skip this.

## Vercel
  npm i -g vercel
  cd this-folder && vercel --prod
Then Project > Settings > Domains > add digitaltheory.co.in. vercel.json already holds trailing slashes and all 301 redirects.

## Netlify or Cloudflare Pages
Drag this folder into the dashboard (or connect the repo, publish dir = this folder). `_redirects` holds the 301s. Add the custom domain in settings.

## cPanel / Apache hosting
Upload everything, including the hidden `.htaccess`, into public_html (replace the old site files). `.htaccess` holds HTTPS, trailing slash and the 301s.

## After it is live
1. Open https://digitaltheory.co.in/sitemap.xml and /robots.txt to confirm.
2. Test: /services/seo/ should 301 to /growth-marketing-agency/.
3. Search Console: submit sitemap.xml, then Inspect URL > Request indexing for the home page and each service page.
4. Paste your Apps Script URL into FORM_ENDPOINT in book-the-audit/index.html so leads reach the sheet.
