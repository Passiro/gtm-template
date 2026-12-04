# Passiro CMP for Google Tag Manager

Install the [Passiro](https://passiro.com) cookie banner through Google Tag Manager, with Google Consent Mode v2
handled the way Google asks for Tag Manager: the defaults are set in Consent Initialization and every choice is applied
with Tag Manager's consent API.

## What the tag does

On **Consent Initialization - All Pages**, in this order:

1. Sets Passiro's Google developer ID.
2. Sets the Consent Mode defaults: denied in the EEA, the UK and Switzerland, your choice everywhere else, and your
   own defaults for specific regions. `security_storage` is always granted.
3. Applies `url_passthrough` and `ads_data_redaction` (both optional).
4. Reads no cookie. A returning visitor's stored choice is applied as soon as the banner script has checked that it is
   still valid (your re-prompt period, and with consent sharing the group's rules), not before.
5. Loads the Passiro banner and applies every consent choice the visitor makes, in the same page view.

The tag never calls `gtag()` and contains no Custom HTML.

## Setup

1. In Google Tag Manager, add the **Passiro CMP** tag from the Community Template Gallery.
2. Enter your **Passiro site ID**. In the Passiro dashboard, open your domain and then Implementation. It is the
   value of `data-site-id` in the script tag shown there.
3. Set the trigger to **Consent Initialization - All Pages**.
4. Optional: change the defaults outside the EEA, add defaults for specific regions, or change the advanced options.
5. Fire your Google tag once per page, for example on **Initialization - All Pages**. A Google tag on two triggers
   sends two page views, and the second one keeps the consent state from when it was created.
6. Preview with Tag Assistant, then publish.

If the Passiro script tag is already on your pages, keep it or remove it. When it is present, the tag detects it and
only sets the developer ID, so nothing is loaded twice, and writes a warning to the browser console. Use one of the
two for a clean setup.

## Fields

| Field | Default | What it does |
|---|---|---|
| Passiro site ID | (required) | Your site in Passiro. |
| Default outside the EEA, the UK and Switzerland | Denied | Where Passiro shows no banner, these defaults stay in force. |
| Defaults for specific regions | (none) | ISO 3166-1 or 3166-2 codes (for example `US-CA, BR`) with Granted or Denied. EEA, UK and Swiss codes are never granted. |
| Wait for update | 500 ms | How long Google tags wait for the visitor's validated stored choice or new choice. Minimum 500. A tag that fires later than this before the choice is known uses the defaults. |
| url_passthrough | On | Passes ad click information through URLs while consent is denied. |
| ads_data_redaction | On | Redacts ads data while `ad_storage` is denied. |
| Push the dataLayer event | On | See below. |

## Version 1.1.0 and the Passiro script

Version 1.1.0 needs passiro.js from bundle 1.16. Version 1.0.0 applied a stored choice from the cookie before the
banner script had checked it, so an expired choice, or one withdrawn on another site of the same domain, could reach
your tags first. Update the template from the Community Template Gallery. Consent sharing between your sites is only
switched on for Tag Manager installations that use version 1.1.0 or later.

## Tags without built-in consent checks

Google tags (GA4, Google Ads, Floodlight) read Consent Mode by themselves. For other tags, for example a Meta pixel
in a Custom HTML tag, Passiro pushes this event to the dataLayer on every page view and whenever the visitor makes or
changes a choice:

```js
{
  event: 'passiro_consent_update',
  passiro_reason: 'default' | 'stored' | 'choice',
  passiro_necessary: true,
  passiro_preferences: true | false,
  passiro_statistics: true | false,
  passiro_marketing: true | false,
  passiro_consent_id: '...'
}
```

Create a Custom Event trigger for `passiro_consent_update` with the condition that a Data Layer Variable for
`passiro_marketing` (or `passiro_statistics`) equals `true`, and keep the tag's additional consent checks on. The tag
then fires in the same page view as the visitor's choice. Use the firing option "Once per page" for base codes such as
pixels.

## Support

Questions and problems: [passiro.com](https://passiro.com) or an issue in this repository.

## License

Apache License 2.0. See [LICENSE](LICENSE).
