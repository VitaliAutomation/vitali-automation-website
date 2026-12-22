# Vitali Automation website — World Cuisine and pricing update

Release date: 22 December 2026. Complete GitHub Pages source, based on the supplied
`vitali-automation-website-main.zip` (commit 426a4ae4907153546582867a86eed75fbc34f4ba).
The original website source is preserved.

## What's new

- UK Google Play monthly subscription price: £2.99. Regional and other store
  prices are determined at purchase.
- World Cuisine: more than 1,400 complete free recipes in 13 languages.
  The publication preview showed 1,483 complete recipes and 14 discovery-only
  entries. Browsing and viewing does not require a paid subscription.
- Free personal cookbook: up to 20 saved recipes; existing saved recipes are
  retained after subscription cancellation. Optional AI access adds storage
  and monthly AI allowances.
- Current descriptions for the cookbook, World Cuisine, AI features, meal
  planning, shopping and import tools. Removed obsolete release/testing copy.
- Replaced the home screenshot and added five new screenshots, for 13 in the
  product gallery. All six supplied images are kept unmodified.
- Google Play product link added; iOS described as coming soon, pending
  confirmation of Apple production release.
- Updated the product and price facts in Terms of Use. Privacy Policy and
  Data Deletion pages remain byte-for-byte unchanged.
- Original layout, styling, logo, navigation, domain, SEO files and site
  configuration retained.

## Upload

Extract the ZIP to a separate folder. Upload the files directly to the root
of `VitaliAutomation/vitali-automation-website` (main branch).
Do not upload an extra containing directory. For an existing repository,
uploading only the changed and new files below is sufficient:

- `index.html`, `404.html`, `recipe-assistant.html`, `subscriptions.html`,
  `support.html`, `terms.html`, `README.md`
- `app-cookbook-home.webp` (replacement)
- `app-cookbook-chapters.webp`, `app-cookbook-tools.webp`
- `app-world-cuisine.webp`, `app-world-cuisine-recipe.webp`,
  `app-world-cuisine-ingredients.webp`

Keep the existing `CNAME` and `.nojekyll` files and GitHub Pages main/root
configuration unchanged.

## Validation and next steps

Local checks covered all pages, asset references, fragment targets, screenshot
bytes and dimensions, gallery count, old price removal, JavaScript syntax,
preserved files and HTTP responses. All passed. Browser rendering was not
verified because the local Chromium executable is absent. This is a completed
source update, not a live deployment or a confirmation of store rollout.

Before publishing, confirm that the public Android version supports free
World Cuisine and that the new UK price is effective. After uploading, check
the GitHub Pages deployment and hard-refresh the live website. Check the
mobile menu, the screenshot gallery and the pricing page on real devices.
Update the iOS availability label and, if appropriate, add an App Store link
after Apple production availability is confirmed.
