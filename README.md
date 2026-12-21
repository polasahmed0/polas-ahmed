# polasahmed.com — static website

19 pages, fully responsive, no build step. Upload the whole folder to any host and it works.

## What's inside

```
index.html                       Home
about.html                       About
services.html                    Services overview
  seo-aeo.html                   ├─ SEO & AEO
  google-ads.html                ├─ Google Ads (PPC)
  facebook-ads.html              ├─ Facebook Ads
  tracking-setup.html            ├─ Tracking Setup
  website-design.html            ├─ Website Design
  ecommerce-development.html     ├─ E-commerce Development
  video-editing.html             ├─ Video Editing
  social-media-management.html   └─ Social Media Management
case-studies.html                Case studies (8, filterable)
freebies.html                    Free resources
contact.html                     Contact
blog.html                        Blog (footer-linked only)
locksmith-marketing.html         Locksmith outreach landing page (footer-linked)
privacy-policy.html              Privacy Policy
return-policy.html               Return Policy
404.html                         Not found
sitemap.xml  robots.txt
assets/css/style.css             All styling
assets/js/main.js                All behaviour
assets/img/                      Logo, white logo, favicon
```

## Deploy

**Any shared host / cPanel:** upload everything inside this folder to `public_html`.
**Netlify / Vercel / Cloudflare Pages:** drag the folder in. No build command, no output directory.
**GitHub Pages:** push the folder contents to the repo root or `/docs`.

Then set the 404 page to `404.html` (Netlify and Cloudflare pick it up automatically) and submit `sitemap.xml` in Google Search Console.

## Things to change before launch

| What | Where |
|---|---|
| Social media URLs (currently `/polasahmed` guesses) | `build`-time values — search `SOCIAL_URLS` equivalents in each HTML, or find/replace the handles |
| Real client names/photos on testimonials | search `tauthor` in the HTML |
| Form handling (see below) | `assets/js/main.js` |
| Calendly/Cal.com link if you'd rather use that than the built-in booking | `assets/js/main.js` |
| Google Analytics / GTM / Meta Pixel | paste the snippet before `</head>` in each page |

### Form handling

Right now every form (contact, newsletter, freebies, locksmith, booking) validates in the
browser and then opens the visitor's email client pre-filled to `info@polasahmed.com`. That
works everywhere with zero backend, but it loses people who don't have a mail client set up.

To switch to a proper form endpoint (recommended), use Formspree, FormSubmit, Web3Forms or
your host's PHP mailer:

1. Open `assets/js/main.js`
2. Find the block beginning `$$('form[data-mailto]')`
3. Replace the `window.location.href = 'mailto:' + ...` line with a `fetch()` POST to your endpoint.

The booking modal writes a full summary into both a WhatsApp message and an email, plus
generates a real `.ics` calendar file — those keep working either way.

## Contact details used throughout

- Email: info@polasahmed.com
- Phone / WhatsApp: +880 176 401 1198
- Office: Paurashava, Kushtia, Bangladesh

Change them with a find-and-replace across all `.html` files plus `assets/js/main.js`
(constants `WA_NUMBER` and `EMAIL` at the top).

## Browser support

Chrome, Edge, Safari, Firefox — current and previous two versions. iOS Safari 14+.
No frameworks, no jQuery, no build tooling. Fonts load from jsDelivr with a system fallback.
