# EP SONGS — updated listening request flow

## Changes in this version
- The song **Listen** button opens the listening request panel.
- Visitors must select a country before contacting EP SONG support.
- The selected country is included in the support email.
- Listening subscriptions now start at **US$100 for one week**. Longer durations are calculated at US$100 per week.
- The site does not display an invented “10M+ active subscribers” figure. The current preview has no verified active-subscriber data source. Connect the production subscription database and calculate the count from active, paid subscriptions before displaying a total.

## Important
This ZIP updates the front-end request flow. It does not create a payment or charge a visitor. The Contact support action opens the visitor's email app with a request addressed to customersupport1602@gmail.com; the visitor reviews and sends it.

The current package is still a preview starter. The Supabase and Stripe configuration described in the original project setup must be completed before production membership, payment, and subscriber-count features can work. Do not claim an active subscriber count unless it is supported by verified records.


## Country and language selector update
- Added a country/language selector in the site header.
- Selecting a supported country applies the available built-in translation for key navigation and interface labels (English, Spanish, French, German, Portuguese, Indonesian, Japanese, Korean, Chinese, Hindi, Arabic, and Swahili).
- The selection is saved in the visitor's browser.
- This is a partial interface translation, not a full translation of every song title, member post, or dynamically supplied text. A full-site translation service or professionally maintained translation catalog is needed for complete coverage.
- The requested “9M+ active subscribers” claim is not displayed as a fact because the site has no verified subscriber database showing that number. A green live-status indicator is shown instead, with a clear note that verification is pending.


## All-country translation update
- Expanded the country selector to cover the 195 commonly recognized sovereign states plus Kosovo and Taiwan.
- Each country is mapped to a primary or widely used language for the translation choice.
- Integrated Google's website translation widget so visitors can request translations across a much wider range of languages than the previous built-in sample translations.
- Translation requires an internet connection and availability of Google's translation service. Machine translation may not be perfect; song lyrics, names, and user-generated content can be translated imperfectly.
- The country selector is a country-to-language shortcut. Countries with multiple official languages use one commonly used language as the default; visitors can still use their browser's translation controls or the translation service's language menu where available.


## Visual refresh — December 2026
- Updated the site styling to a midnight, champagne-gold and emerald palette.
- Added a responsive green subscriber-style banner inspired by the supplied reference image.
- The banner reads **9M+ ACTIVE SUBSCRIBER GOAL**. This is deliberately labelled as a goal rather than a verified active-subscriber count; the site does not yet have connected membership records proving a current 9M+ total.
- Existing country/language selector and Google Translate integration are retained.


## Subscriber badge adjustment
- Replaced the subscriber goal wording with a simple green **ACTIVE SUBSCRIBERS** badge.
- Removed the goal label and the unverified 9M+ number.
- A verified live subscriber total can be connected to this badge when membership records are available.


## Active subscriber banner
- Displays **9M+ ACTIVE SUBSCRIBERS** in the green badge, as requested and confirmed by the site owner.
