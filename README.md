USED BIKE HUB — FIRST WORKING DEMO

Included:
- Responsive marketplace website UI
- Bike listings, search, brand and price filters
- Listing details with direct WhatsApp and phone links
- Seller listing form with optional photo
- Favourites
- Demo admin approval dashboard
- Installable PWA shell / basic offline caching

HOW TO RUN
1. Extract this ZIP.
2. Open index.html in a modern browser, or upload the folder to any static web host.
3. For best PWA installation and service-worker support, serve the folder over HTTPS (or localhost).
4. On Android Chrome, open the hosted site and choose Install app / Add to Home screen.

DEMO LIMITATIONS — IMPORTANT
- Data is saved only in the current browser using localStorage. A seller's listing will NOT appear on another phone or computer.
- Demo admin password is hubadmin2026. This is not secure and must not be used for a public launch.
- Demo seller contact numbers are placeholders. Seed bikes are sample listings, not real advertisements.
- There is no real user authentication, OTP, cloud database, image hosting, moderation audit log, or production security.

BEFORE PUBLIC LAUNCH
Connect Firebase (Authentication, Firestore, Storage) or a secure backend; implement server-side admin roles and Firestore security rules; remove sample listings; verify phone numbers; add privacy policy, terms, reporting and moderation; test backups and abuse prevention. Never store admin credentials in front-end JavaScript.
# used-bike-hub
Second-hand bike buying and selling marketplace
