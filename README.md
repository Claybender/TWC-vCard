# TWC vCard Landing Page

A production-ready static vCard landing page for The Wellness Collective, a mental health center in Mobile, AL. Patients can tap a link or scan a QR code to instantly save the practice's contact information to their phone — no app required.

## Files

| File | Description |
|------|-------------|
| `index.html` | Patient-facing vCard landing page. Primary deliverable. |
| `contact.vcf` | vCard 3.0 file downloaded when patient taps "Add to Contacts." |
| `qr.html` | Print-ready QR code page. Print and display at the practice. |
| `handoff.html` | Reference guide for the web management company. |
| `README.md` | This file. |

## Deployment

Deploy to Vercel by importing the GitHub repo at [github.com/Claybender/TWC-vCard](https://github.com/Claybender/TWC-vCard). Zero configuration needed — Vercel detects the static site automatically.

After deployment, update the `LANDING_URL` variable at the top of `qr.html` to the live Vercel URL, then push to regenerate the QR code.

## Local Development

No build tools needed. Open `index.html` directly in a browser.

```
open index.html
```

For the QR code page, open `qr.html` in a browser with internet access (loads QR library from CDN).

## Customization

To change the URL encoded in the QR code, edit the `LANDING_URL` constant at the top of `qr.html`:

```js
const LANDING_URL = "https://twc-vcard.vercel.app";
```

Replace the value with the new URL and push to deploy.

## License

© 2026 The Wellness Collective. All rights reserved.
