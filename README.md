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

## Let visitors use it without a key
You need a free Cloudflare account. Keep billing off in Google AI Studio.

1. In the Cloudflare dashboard, open **Workers & Pages**, create a Worker from the Hello World starter, name it `art-finder` and deploy it.
2. Choose **Edit code**, replace everything with the contents of `worker.js`, and deploy.
3. Open **Workers KV**, create a namespace named `art-finder-limits`.
4. In your Worker, open **Bindings > Add binding > KV namespace**. Variable name: `LIMITS`. Pick that namespace.
5. In the Worker's **Settings > Variables and Secrets**, add:
   - `GEMINI_KEY`, type **Secret**: your Gemini API key
   - `ALLOWED_ORIGIN`, type **Text**: `https://YOUR-USERNAME.github.io` (lowercase, no slash or folder at the end)
6. Deploy, then copy the Worker's address (it ends in `workers.dev`).
7. In `index.html`, find `const PROXY_URL = "";`, paste the address between the quotes and upload the file to GitHub.

Limits are 10 photos per visitor and 200 in total per day (days start at 00:00 UTC). Change them at the top of `worker.js`. The counts are approximate.

### Google's rules for a free public site
- Visitors from the EEA, UK and Switzerland need the paid service, so the Worker blocks them.
- It must not be aimed at, or likely to be used by, people under 18.

## How it works
- Google Gemini looks at the photo and suggests the artwork.
- Wikipedia and Wikidata are checked for a matching title and artist, to confirm the museum.
- If there is no match, the museum is labeled as an unverified guess.

## Label scanning
Add a photo of the museum label, alone or with the artwork. Fill the frame with the label and avoid glare.

## Fixing a wrong answer
Open **Is this wrong?** under a result, type the right title or artist and choose **Look it up again**. It counts as another lookup toward any limits. If you had just saved the wrong answer, that save is removed.

## Saved artworks
Press **Save artwork** to keep a result. Saves stay in that browser only and don't sync between devices.

Saved works are grouped by museum. The map shows verified museums that have coordinates in Wikidata, using Leaflet and OpenStreetMap. Works saved before this update are grouped but not pinned; remove and save them again to add a pin.

## Backup and restore
**Back up to a file** downloads your saved artworks. Choose that file under **Restore** on any device to add them. Works already saved are skipped. Your API key is not included.

## Limits
- Free Gemini use has rate limits, and Google may use uploads to improve its products.
- Lesser-known works may not be recognized or may be misidentified.
