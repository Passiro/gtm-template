# Changelog

## 1.0.0

- First release: Consent Mode v2 defaults per region (always denied in the EEA, the UK and Switzerland), the
  returning visitor's stored choice applied at once from the `passiro_consent` cookie, passiro.js loaded in Tag
  Manager mode, every consent state applied with `updateConsentState`, Passiro's Google developer ID, and the
  `passiro_consent_update` dataLayer event.
- Its three warnings (passiro.js already runs on the page, the tag already ran, passiro.js could not be loaded) are
  written to the browser console on live pages too, not only in Preview.
- Always loads passiro.js from `https://cdn.passiro.com/passiro.js` (no test channel in the public template).
