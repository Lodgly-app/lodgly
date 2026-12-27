# Lodgly Static Website (DreamHost Ready)

Files to upload to your DreamHost domain folder (usually `/home/your-user/yourdomain.com/`):

- `index.html` — Marketing & App Store landing page
- `privacy.html` — App Store **Privacy Policy URL** (`https://yourdomain.com/privacy.html`)
- `support.html` — App Store **Support URL** (`https://yourdomain.com/support.html`)
- `styles.css` — Shared styling

## Before going live
1. Replace `lodglysupport@icloud.com` in `index.html`, `privacy.html`, and `support.html` with your real support email.
2. Once your App Store link is live, update the `Coming Soon to iPhone` button in `index.html` to point to your App Store URL.

## Uploading to DreamHost
1. Log in to DreamHost Panel → **Websites → Manage Websites → Files** (or use SFTP like Cyberduck / FileZilla).
2. Upload `index.html`, `privacy.html`, `support.html`, and `styles.css` into your domain's root web directory.
3. Visit `https://yourdomain.com`, `https://yourdomain.com/privacy.html`, and `https://yourdomain.com/support.html` to confirm they load.

## After your 3-month DreamHost trial
You can host these exact 4 files for **$0/month** forever on **Cloudflare Pages** or **GitHub Pages** while keeping your domain name.
