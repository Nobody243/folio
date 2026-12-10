# Privacy

FOLIO is a student project, not a commercial service. This page describes what the live demo stores and why.

## What is stored

- **Account.** If you sign up, your email address, a password (held by Firebase Authentication, never visible to the author in readable form) and the display name you choose.
- **Search history.** While you are signed in, the search terms you enter are saved against your account in Firebase Firestore. They are used only to show you recommendations.

You can search without an account. In that case nothing about you is stored.

## What is not collected

- No analytics, advertising or tracking scripts.
- No payment details. FOLIO does not sell anything; every listing links to the merchant's own site.

## Where it goes

- Accounts and search history are held in Google Firebase.
- To build recommendations, your list of search terms is sent to the FOLIO backend. It is sent without your email address or account ID and is not stored there.
- Nothing is sold or shared with anyone else.

## Cookies

FOLIO sets no tracking cookies. Firebase keeps you signed in using storage in your own browser, which is necessary for sign-in to work.

## Deleting your data

Open an issue at https://github.com/Nobody243/folio/issues asking for deletion (do not post your password), or contact the author through https://github.com/Nobody243. Your account and search history will be removed.

## Product data

Listings come from publicly available catalogue pages. Product names, images and trademarks belong to their respective brands. FOLIO is not affiliated with, endorsed by or sponsored by any of them. A brand that wants its listings removed can ask through the same issue tracker.

Last updated: 10 December 2026.
