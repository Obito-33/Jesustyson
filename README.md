# JesusTyson33 — AI Video Creation Studio

Static portfolio and enquiry website for AI-assisted video creation services.

## Pages
- `index.html`: service portfolio, project showcase, pricing information, contact form and WhatsApp enquiry links.
- `free-games.html`: separate free-games landing page.
- `Base code`: retained legacy source snapshot; it is not loaded by the current site.

## Run locally
Open `index.html` in a browser, or serve the repository with any static HTTP server. No build step or backend is currently required.

## Contact form behavior
The contact form validates the required name, phone and project idea fields, then prepares a WhatsApp message to the configured business number. It does not submit to a database or store enquiries on a server. If the browser blocks the WhatsApp popup, the page now displays a direct fallback link and keeps the entered form values.

## Deployment
The site can be hosted on GitHub Pages or any static hosting provider. Keep the WhatsApp contact number and social profile links current before publishing. External fonts, icons and showcase images require an internet connection.

## Current scope
The page is a service portfolio, not an AI video generation backend. Actual video generation, payment processing, order management and customer enquiry storage are not implemented in this repository.
