# MUGOYA COMPUTERS AND ACCESSORIES

Responsive website for computer sales, repairs and accessories. WhatsApp: **+256 702 493099**. Preferred domain: **mugoyacomputers.com**.

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `mugoya-computers`).
2. Upload all files and the `assets` folder, preserving the folder structure.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Use the published URL shown by GitHub Pages.

## Connect your domain
In Settings → Pages, enter `mugoyacomputers.com` as the custom domain, then add the DNS records GitHub provides at your domain registrar.

## Update products
Edit `products.json`. Set `name`, `category`, `price` (number in UGX, no commas) and `image` (path under `assets/`). Upload photos into `assets/` when adding products.

## Admin dashboard limitation
This is a static GitHub Pages website; it does not include a secure online admin login/dashboard. Catalogue changes are made by editing `products.json` and uploading images in GitHub. A true browser-based admin panel requires a CMS/backend with authentication and file storage.
