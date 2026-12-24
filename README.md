# OSTELO website

A responsive, single-page website starter for OSTELO Backpackers Hostel, Andheri East, Mumbai.

## Preview locally
Open `index.html` in a browser. For a local server, run `python -m http.server 8000` from this directory and visit `http://localhost:8000`.

## Before launch
- Replace stock Unsplash photographs with approved OSTELO property photographs.
- Add and verify the official booking email and WhatsApp number.
- Confirm the displayed address and map pin with the property team.
- Confirm room descriptions, facilities, rates and booking policies before publishing.
- Add a canonical URL and sitemap after the production domain is finalised.

## Publishing
This is a static HTML/CSS/JavaScript project suitable for GitHub Pages. Keep the feature branch for review; do not publish until business contact details and imagery are approved.

## Privacy
Do not add private financial information, investor terms, JV agreements, credentials, customer records or API keys to this public repository.


## Technical audit — 24 December 2026

- The website source is present on `feature/ostelo-website`; the default `main` branch still contains only the starter README. Keep the website on the feature branch until reviewed and approved.
- Added social-sharing metadata and a local SVG favicon.
- Updated the embedded map query to use the listed property address. Verify the resulting pin in Google Maps before launch; an address search is not proof of the exact entrance.
- Corrected the mobile navigation Escape-key behaviour so focus returns to the menu button.
- Added visible keyboard-focus styles.
- Removed the enquiry-section location button because it did not initiate an enquiry. Booking email and WhatsApp remain intentionally unpublished until verified.
- Stock photography remains in use and must be replaced with approved OSTELO property photographs or clearly approved illustrative images.
- Canonical URL, sitemap and production social-image metadata remain pending until the production domain and approved image are known.
- No financial, investor or JV information was added.
