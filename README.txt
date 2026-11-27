G. SURESH & CO. — STATIC WEBSITE
No backend, database, account system or build step is required.

EDIT PRODUCTS
On index.html, click Edit Deals or Quick Add Deal to use the built-in editor. You can also open editor.html separately. Add or edit products, upload images, set prices and offer dates, then Save to browser draft.
Drafts are local to the browser; they do not change the live site.
Use Download backup to preserve all products and photos as JSON.
For Excel, download the CSV template and save your edited sheet as CSV UTF-8. Import it and confirm the preview. XLSX is not supported. Import replaces the draft list.
Use image URLs in CSV; use the editor to upload photos. JSON backups preserve embedded photos without Excel cell limits.

PUBLISH
Click Export website ZIP, extract it, and upload the extracted files to the GitHub Pages publishing folder. Replace old files and commit. Do not upload the ZIP itself.
For a new repository: Settings > Pages > Deploy from a branch > choose your branch and folder containing index.html.
All paths are relative, so repository subpaths work. No server or package install is needed.
The editor and export-bundle.js can be kept locally rather than published; keep them together with the other files for offline editing/export.

TODAY'S DEALS
Offer label and/or reduced price enables a deal. Optional dates use Asia/Kolkata. End dates are inclusive. Blank dates keep an offer active until removed. Expired deals revert to regular prices in the storefront. The visitor's device clock determines today's date.
Initial deals and prices reproduce the reference screenshot supplied by the store owner. Review their current validity before promoting them. Blank offer dates keep offers active until edited.
Hidden products are still present in source and exports. Do not store secrets or private data in this static catalog.
External image URLs and Google Fonts need internet access; uploaded photos and bundled assets work offline.
