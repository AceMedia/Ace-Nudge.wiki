# FAQ

## Do visitors need an account?

No. A push subscription belongs to the browser, and the newsletter to an email address. What a browser follows is tied to a token kept in that browser.

## Does it use a third-party push or email service?

No. The plugin signs and encrypts Web Push itself and sends it straight to the browser makers' push services. Email goes through `wp_mail()`, so it uses whatever transport the site already has.

## Does it work with a full-page cache or a CDN?

Yes, that is what it was designed around. The page holds nothing personal, the public routes use no nonce, and the notification list is worked out in the browser from one public feed. See [[Operations]] for the few addresses a cache should treat with care.

## Why did nothing happen after I activated it?

The default mode is `off`. Set `ACE_NUDGE_MODE` in `wp-config.php`. See [[Installation]].

## How do I test without notifying real people?

Use `test` mode. The front end only shows to a browser that visited `?ace_nudge_preview=1`, the newsletter only goes to `ACE_NUDGE_TEST_EMAILS`, and push only goes to the subscriber ids in `ACE_NUDGE_TEST_PUSH`. See [[Configuration]].

## Does it work on iPhone and iPad?

Only once the site has been added to the Home Screen, which is Apple's rule for web push. The site needs a web app manifest, supplied through `ace_nudge_manifest_url`. See [[Push-Notifications]].

## How often will people be notified?

Grouped alerts go out at most once an hour, at most `daily_cap` times a day (3 by default), and not during quiet hours (21:00 to 08:00 by default). Live event alerts and order updates are immediate and are not counted.

## What counts as an "update" to a story?

A changed title, or about 200 characters of text added or removed. A typo fix does not. Change the rule with `ace_nudge_is_real_update`. See [[Developer-Guide]].

## Where is the age check answer stored?

Nowhere. The year of birth is checked in the browser, and only the fact that the check was passed is sent and logged. See [[Privacy-and-Consent]].

## How does someone stop?

Push: the panel's "Turn off and delete my subscription", the "Stop alerts" action on any notification, or blocking notifications in the browser. Email: the unsubscribe link in every email, or the mail client's one-click unsubscribe. Either way the subscription and its follows are deleted and only a hashed line stays in the consent log.

## Can I send a one-off campaign?

Not yet. There is no campaign composer, send queue or bounce handling. Another plugin can push a one-off message to readers who opted in to its own alert with `Ace_Nudge_Dispatch::broadcast()`. See [[Developer-Guide]] and [[Shared-List-Design]].

## What are the live event and selection list features?

Optional integrations. A site that supplies scheduled live events can let readers follow one for alerts at its start, on each score change and at its end. A site where visitors build a list of selections (a saved list, basket or watch list) can offer an opt-in reminder before the first item starts and opt-in price alerts. Neither does anything unless the site supplies the data. See [[Hooks-and-Browser-API]].

## Does it need WooCommerce?

No. With WooCommerce active it adds order updates on a device, a choice over optional emails, and back in stock and price drop emails. See [[WooCommerce]].

## Can I change the wording or the colours?

Yes, with `ace_nudge_wording` and `ace_nudge_brand`, and with CSS custom properties for the bubble. See [[Hooks-and-Browser-API]].

## Where do I report a bug or a security problem?

Bugs: [issues](https://github.com/AceMedia/Ace-Nudge/issues). Security problems: privately, as set out in the [security policy](https://github.com/AceMedia/Ace-Nudge/blob/main/SECURITY.md).
