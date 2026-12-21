# Invoice project — Vercel deployment

This is a standalone static HTML project.

## Deploy
1. Extract this ZIP.
2. Put the `invoice-vercel-project` folder in a GitHub repository (or upload its contents).
3. In Vercel, choose Add New -> Project and import that GitHub repository.
4. Framework Preset: Other.
5. Build Command: leave blank.
6. Output Directory: leave blank (or `.` if Vercel requires a value).
7. Deploy.

The entry file is `index.html`.

## Important behavior
- Saved products and invoice history use browser localStorage. They remain in that browser profile and origin; they do not sync between devices or browsers. Moving from the WordPress URL to the Vercel URL will not automatically move existing saved data.
- The HTML references images hosted on the old ProFreeHost WordPress site using HTTP URLs. On an HTTPS Vercel site, browsers may block those images as mixed content. Change those image URLs to HTTPS if the old host supports it, or download the images and include them in this project.
- The page includes business and bank details. Confirm you are authorized to publish those details before deploying publicly.
