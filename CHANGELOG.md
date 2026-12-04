# Changelog

## 1.1.0

- The tag no longer reads the `passiro_consent` or `passiro_usp` cookie and no longer applies a stored choice in
  Consent Initialization (the `get_cookies` permission is gone). A returning visitor's choice reaches Consent Mode only
  after passiro.js has validated it (the domain's re-prompt period; with consent sharing, the group's rules), as an
  update through `Passiro.onConsent`. Google tags that fire before that wait up to "Wait for update" and otherwise use
  the defaults. Version 1.0.0 could apply an expired choice, or one withdrawn on another site of the same domain.
- `PassiroConfig.contract` is `2`, so passiro.js knows the defaults came from this version. Requires passiro.js from
  bundle 1.16 (VER 2.16.0) for the validated stored choice; with an older bundle a returning visitor's choice is
  applied when the bundle signals it.

## 1.0.0

- First release: Consent Mode v2 defaults per region (always denied in the EEA, the UK and Switzerland), the
  returning visitor's stored choice applied at once from the `passiro_consent` cookie, passiro.js loaded in Tag
  Manager mode, every consent state applied with `updateConsentState`, Passiro's Google developer ID, and the
  `passiro_consent_update` dataLayer event.
- Its three warnings (passiro.js already runs on the page, the tag already ran, passiro.js could not be loaded) are
  written to the browser console on live pages too, not only in Preview.
- Always loads passiro.js from `https://cdn.passiro.com/passiro.js` (no test channel in the public template).
