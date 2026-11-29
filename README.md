# Malhotra Feeds website

A simple, fast website that works on any phone. No build step: Vercel serves these files as they are.

## Files
- `index.html`: all the page text. Anything in [square brackets] needs your real details.
- `script.js`: put your WhatsApp and phone numbers in the first two lines.
- `styles.css`: colours and layout.
- `assets/logo.png`: your logo.

## Before going live, fill in everything in [square brackets] in `index.html`
1. Each product's one-line description.
2. The raw materials you sell.
3. A few lines about your business (About section).
4. Delivery note (Contact section).
5. (Done) Your logo is in `assets/logo.png`. To change it, replace that file with a new one of the same name.

## Putting it on Vercel with your domain
1. Create a free GitHub account, make a new repository (e.g. `malhotra-feeds-site`),
   click "uploading an existing file" and drag in everything in this folder (including the `assets` folder).
2. In Vercel: Add New → Project → import that repository → Framework: "Other" → Deploy.
3. Move your domain: open the OLD project → Settings → Domains → remove your domain.
   Then open the NEW project → Settings → Domains → add your domain (and www).
   The DNS records stay the same, so it switches over within minutes.
4. Check the new site opens on your domain, then delete the old project:
   old project → Settings → (scroll to the bottom) Delete Project.

To change text later: edit the file on GitHub (pencil icon) and save. Vercel updates the site automatically in about a minute.
