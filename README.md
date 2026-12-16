# Karta Plus

Digital loyalty cards for shops in Algeria. Customers collect stamps on
their phone instead of carrying a paper card.

**Live app:** https://kartaplus.isroot.in

## How it works

1. A customer joins a shop's loyalty card by scanning its Join QR Code.
2. On each visit, the customer scans the shop's Stamp QR Code to earn
   1 stamp.
3. At 8/8 stamps, the customer receives a unique reward code that can be
   used once. The card then resets to 0/8.

## Why not paper?

- The card lives on the customer's phone — it cannot be lost or forgotten.
- The Stamp QR Code rotates, so stamps cannot be faked with a screenshot.
- Stamps are counted automatically — no pen, no arguments.
- The reward code works once only, then the card resets by itself.
- No printing costs, and the reward can be changed anytime.

## For shops

Shops start with a 14-day free trial. Shop accounts are created through
WhatsApp onboarding from the app's shop sign-in page.

## Tech

- Phone-first web app (PWA) — installable from the browser, no app store
  needed
- Firebase (Auth, Firestore)
- Hosted on GitHub Pages
