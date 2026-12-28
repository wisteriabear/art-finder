# Art Finder

Upload a photo of an artwork to see its title, artist, museum and history.

## Put it online with GitHub Pages
1. Sign in at github.com and create a **public** repository, for example `art-finder`.
2. Choose **Add file > Upload files**, add `index.html` and `README.md`, then commit.
3. Go to **Settings > Pages**. Under **Build and deployment**, pick **Deploy from a branch**, then `main` and `/ (root)`. Save.
4. After a few minutes your site is at `https://YOUR-USERNAME.github.io/art-finder/`.

## Add your key
Create a key at https://aistudio.google.com/api-keys and paste it into the site's Setup box.

**Never put your key in the code or commit it to GitHub.** Anyone could copy it.

## How it works
- Google Gemini looks at the photo and suggests the artwork.
- Wikipedia and Wikidata are checked for a matching title and artist, to confirm the museum.
- If there is no match, the museum is labeled as an unverified guess.

## Saved artworks
Press **Save artwork** to keep a result. Saves stay in that browser only and don't sync between devices.

Saved works are grouped by museum. The map shows verified museums that have coordinates in Wikidata, using Leaflet and OpenStreetMap. Works saved before this update are grouped but not pinned; remove and save them again to add a pin.

## Backup and restore
**Back up to a file** downloads your saved artworks. Choose that file under **Restore** on any device to add them. Works already saved are skipped. Your API key is not included.

## Limits
- Free Gemini use has rate limits, and Google may use uploads to improve its products.
- Lesser-known works may not be recognized or may be misidentified.
