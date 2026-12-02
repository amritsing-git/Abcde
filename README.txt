ALYREN FULL REPAIR — BUTTONS + PRODUCT PHOTOS + CUSTOMER STORE

This package uses the files uploaded in the latest conversation and restores the missing
button functions in app.js. It also includes the product photo upload/gallery support.

FILES TO REPLACE IN YOUR PROJECT ROOT
- index.html
- dashboard.html
- app.js
- styles.css
- store.html
- storefront.js
- storefront.css

DATABASE / STORAGE
1. Open Supabase > SQL Editor.
2. Run product_photos_storage_setup.sql once.
   It adds image_urls, creates the product-images bucket and owner/public storage policies.
3. Do not delete any existing tables or business data.

UPLOAD
1. Extract this ZIP.
2. Replace the seven files listed above in the same folder as each other.
3. Upload/publish all seven files together.
4. Open the website and refresh. Cache-busting versions are included.
5. Sign in, open Products > Add product, select up to 3 photos, check preview, and save.
6. Public store shows the first photo on product cards and all photos in product detail gallery.

NOTES
- Existing dashboard layout is kept; only missing functionality and safe overlay behavior were repaired.
- Customer checkout/order submission is still not connected; storefront product buttons can add to local cart but checkout is a future stage.
- If SQL reports an error, stop and send the exact error text.
- The code was syntax-checked locally; live Supabase upload still needs testing in your project.
