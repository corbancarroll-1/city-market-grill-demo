# City Market & Grill: demo site

Demo website concept for **City Market & Grill**, 440 Del Webb Blvd Ste 200, Georgetown, TX 78633 (Sun City). A grill, small grocery and fuel station. Online it has a Facebook page and a Toast ordering link, and the city visitor guide sends people to Facebook.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Georgetown (Central) time. The owner edits one file: `data/hours.json` (holidays and a banner message go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts, headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. Forms have a honeypot and client-side checks; they are demo-only and send nothing. Wire to a real endpoint and validate on the server before launch.
- **Images:** optimized WebP photos from the public Google Maps listing (contributor shots). Swap for the owner's own photos or get permission before launch.

## Pain points it answers
- Nothing they own shows up in search, and the Toast ordering page is hard to find: **"Order online"** is in the header, the hero and under the menu.
- Menu only lives inside Toast: the full menu with prices, in **large, highly readable type** for a Sun City (55+) crowd. Tabs open on breakfast or lunch by time of day.
- People don't know it's a grill, a market and a fuel stop: a "three in one" section.

## Look
Archivo at its widest (signage headlines) + Atkinson Hyperlegible (text, designed for low vision). Forest green and gold.

## To confirm (marked * on the site)
- Phone (512) 864-0528 is from an older list; Toast hides the number.
- Breakfast is listed as "Weekend" on Toast; check weekday breakfast.
- Market and fuel hours may differ from the grill hours shown (5:45 AM daily, to 8 PM weekdays, 7:30 PM weekends).
- Facebook URL is from a 2018-era guide.
