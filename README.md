# FM — Creative Media Studio Website

A responsive portfolio and website for FM, a United States-based creative media studio. The portfolio includes editable projects with video embeds, services, an enquiry form, and a password-protected admin workspace.

## Included

- Updated FM brand, the motto “From Shoot to Scroll,” US-English messaging, and US market contact fields.
- Navy / ocean / sky-blue visual identity retained from the approved palette.
- Portfolio categories for graphic design, video production, photography / videography, and digital marketing.
- A dedicated video-portfolio section linking to the supplied YouTube channel `https://www.youtube.com/@benjamintizazu`. Specific video URLs can be added as individual portfolio projects from the admin workspace.
- Project create, edit, feature, delete, image upload, gallery, and video URL controls.
- Editable service descriptions and site details.
- Contact form with validation, a basic spam honeypot, and per-IP rate limiting. Enquiries are saved to the private admin inbox.
- Privacy and terms information pages.
- Responsive layouts and reduced-motion support.

## Run locally (Windows)

1. Install Node.js 20 or newer.
2. Extract this folder.
3. Copy `.env.example` to `.env`.
4. Set a private `ADMIN_PASSWORD` and a long, random `SESSION_SECRET` in `.env`.
5. Double-click `start.bat`, or run `npm start` in this folder.
6. Open the exact URL printed in the terminal. The app starts at port 3001 and tries subsequent ports if needed. Keep the terminal window open.
7. Open `/admin` on that same host and port to manage the site.

## Required business details before public launch

The website phone number is set to **+19167658630** as requested. The owner has not supplied a real US street address or business email, so those values remain blank / general service-area text. In `/admin` → **Site settings**, add the real business email and (only if appropriate to publish) the actual US business address. Do not publish a placeholder address.

The company name is set to **FM** (display descriptor: creative media studio). Confirm the registered legal entity name separately before adding contracts, invoices, or legal disclosures.

## YouTube portfolio

The supplied channel is linked prominently from the video-portfolio section. The handle URL alone does not provide the stable video IDs needed to create accurate individual embedded project cards. To feature specific videos inside the gallery, add each public YouTube watch URL as a Video Production project in `/admin`; the site will embed each selected video in its project detail view. No video titles or IDs have been invented.

## Admin and content

- Admin: `/admin`
- Projects: `data/projects.json`
- Services: `data/services.json`
- Site settings: `data/settings.json`
- Enquiries: `data/inquiries.json`
- Uploaded media: `uploads/`

The six existing gallery entries remain clearly marked concept visuals. Replace them with completed work before presenting them as the studio's portfolio. No testimonials, client names, certifications, reviews, awards, or performance claims have been invented.

## Privacy and production readiness

The contact form stores enquiries in the server's `data/inquiries.json` file; it does not currently send email notifications. Review the Privacy page and have the policy and Terms page reviewed for your specific business and jurisdiction before launch.

This app uses Node.js built-in modules and JSON file storage. It is intended for a small, single-instance deployment with persistent writable storage. For production, configure `NODE_ENV=production`, use a strong private admin password and session secret, deploy behind HTTPS, configure backups, and consider a managed database, transactional email provider, and stronger production monitoring. Do not deploy with the sample `.env` credentials.

## YouTube / external embeds

The provided YouTube channel is linked from the video portfolio and footer. Individual selected videos can be embedded in project case studies by adding their public watch URLs in the admin workspace. Availability, privacy settings, copyright permissions, playback, and regional access are controlled by YouTube and the channel owner.


## Vercel deployment

The Vercel build extracts the included website archive and publishes the complete static frontend from its `public/` directory. Portfolio, service, and site-setting reads are served from static JSON files. The original Node.js server requires persistent writable storage and is not executed as a Vercel serverless backend. Therefore the admin editor, media uploads, and enquiry inbox remain disabled on the static deployment until a persistent database, object storage, and contact-delivery provider are configured. The deployed admin route displays this limitation instead of collecting an unusable password.
