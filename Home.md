# Ace *NUDGE*

[![Release](https://img.shields.io/badge/release-0.7.2-2271b1)](https://github.com/AceMedia/Ace-Nudge/releases/latest)
[![PHP](https://img.shields.io/badge/PHP-8.1%2B-777bb4?logo=php&logoColor=white)](https://www.php.net/)
[![WordPress](https://img.shields.io/badge/WordPress-6.5%2B-21759b?logo=wordpress&logoColor=white)](https://wordpress.org/)
[![Licence](https://img.shields.io/badge/licence-GPL--2.0--or--later-green)](https://github.com/AceMedia/Ace-Nudge/blob/main/LICENSE)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)](https://github.com/AceMedia/Ace-Nudge/blob/main/assets/notify.js)
[![WooCommerce](https://img.shields.io/badge/WooCommerce-optional-96588a?logo=woocommerce&logoColor=white)](WooCommerce)

![Ace NUDGE](https://raw.githubusercontent.com/AceMedia/Ace-Nudge/main/docs/images/hero.svg)

Notifications, Updates, Digests, Gated Email. Opt-in browser notifications and an email newsletter for WordPress, with consent evidence and an admin overview.

Visitors follow a story, product, category, game or the whole site, with no account. Consent is logged with the exact wording shown. On WooCommerce sites, customers can also turn on order updates, back in stock and price drop alerts.

Current version: **0.7.2**. Requires WordPress 6.5 and PHP 8.1 with the OpenSSL extension. Licence: GPL-2.0-or-later.

## What it does

![How NUDGE works](https://raw.githubusercontent.com/AceMedia/Ace-Nudge/main/docs/images/how-it-works.svg)

| Channel | How a person joins | What they get |
|---|---|---|
| Browser push | Follow button, bell or alerts panel, then the browser's permission prompt | Alerts for what they follow, within a daily cap and quiet hours |
| Email newsletter | Newsletter button or panel, then a double opt-in email | A daily or weekly round-up by category |
| WooCommerce | Checkout, account page or registration | Order updates on a device, and back in stock and price drop emails through WooCommerce's own mailer |
| In-page bell | Automatic, once something is followed | A list of new posts and real updates, worked out in the browser from a public cached feed |

Three things set it apart:

- **No third-party service.** Web Push is sent by the plugin itself, and email goes through `wp_mail()`.
- **Cache friendly.** The page carries only what is true for everyone, and the script decides the rest.
- **Consent first.** Nothing is pre-ticked, each channel has its own consent, and every grant and withdrawal is logged with the wording shown.

## Quick start

1. Install the zip from the [Releases page](https://github.com/AceMedia/Ace-Nudge/releases) and activate it.
2. Add `define( 'ACE_NUDGE_MODE', 'test' );` to `wp-config.php`.
3. Visit the site with `?ace_nudge_preview=1`.
4. When you are happy, set the mode to `on`.

The full steps are on [[Installation]].

## Pages

### Using it

- [[Installation]]: requirements, installing, first run
- [[Configuration]]: constants, modes, every setting, admin screens, blocks
- [[Push-Notifications]]: requirements, VAPID keys, what is sent and when
- [[Newsletter]]: sign-up, contents, unsubscribing
- [[WooCommerce]]: order updates, optional emails, product updates
- [[Privacy-and-Consent]]: what is stored, erased and logged
- [[Operations]]: WP-CLI, cron, limits, going live, deployment
- [[Troubleshooting]]
- [[FAQ]]

### Building on it

- [[Architecture]]: files, classes, cron and request flow
- [[Data-Model]]: the four tables, options and tokens
- [[REST-API]]: routes, parameters and responses
- [[Hooks-and-Browser-API]]: filters, the action, constants, `window.aceNudge.api`
- [[Developer-Guide]]: extending through filters, with examples, plus the optional fixtures and bet slip integrations
- [[Shared-List-Design]]: a proposal for using *NUDGE* as the mailing list for other plugins

### The project

- [[Releases-and-Changelog]]
- [[Contributing]]
- [Security policy](https://github.com/AceMedia/Ace-Nudge/blob/main/SECURITY.md)
- [Source code](https://github.com/AceMedia/Ace-Nudge)
