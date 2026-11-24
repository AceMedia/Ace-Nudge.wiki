# Installation

## Requirements

| Requirement | Why |
|---|---|
| WordPress 6.5 or later | Block registration and script loading strategies |
| PHP 8.1 or later, with the OpenSSL extension | Web Push keys, signing and encryption |
| HTTPS | Browsers only allow service workers and push on secure origins |
| The site at the root of its domain | The service worker is registered with scope `/` |
| WP-Cron running every minute | Live event alerts and selection list reminders. The hourly and daily jobs manage with ordinary WP-Cron |
| A working `wp_mail()` transport | The newsletter and its confirmation |
| WooCommerce | Optional. Adds order updates and product emails |

There are no other dependencies and no build step.

## Install

### From a release

1. Download `ace-nudge-VERSION.zip` from the [Releases page](https://github.com/AceMedia/Ace-Nudge/releases).
2. In WordPress choose Plugins, Add New, Upload Plugin, pick the zip and activate it.

### From source

```
cd wp-content/plugins
git clone https://github.com/AceMedia/Ace-Nudge.git ace-nudge
wp plugin activate ace-nudge
```

A git submodule works the same way. To build a zip yourself, run `bin/build-zip.sh`, which writes `dist/ace-nudge-VERSION.zip` from the current commit.

## First run

The plugin does nothing until it is given a mode, so it is safe to activate on a live site.

1. Add the mode to `wp-config.php`:

   ```php
   define( 'ACE_NUDGE_MODE', 'test' );
   define( 'ACE_NUDGE_TEST_EMAILS', array( 'you@example.com' ) );
   ```

2. Open **Ace NUDGE** in the admin menu. The first line shows the mode. The four tables are created on the first request after activation.
3. On the Settings tab choose the post types to notify about, the daily cap, quiet hours, an age limit if the site needs one, and whether to offer the newsletter. See [[Configuration]].
4. Tell *NUDGE* where the bell goes, if you want one:

   ```php
   add_filter( 'ace_nudge_bell_selector', fn() => '.site-header .search-toggle' );
   ```

5. Visit the site with `?ace_nudge_preview=1`. Follow something, allow notifications, and sign up for the newsletter with your test address.
6. Find your browser's id on the Subscribers tab, add `define( 'ACE_NUDGE_TEST_PUSH', array( ID ) );` and run `wp ace-nudge test_push`.
7. Work through "Going live" on [[Operations]], then set `ACE_NUDGE_MODE` to `on`.

## Updating

Replace the plugin files with the new version. Schema changes are applied on the next request, and there is no other step.

## Removing

Deactivating stops everything but leaves the tables (`PREFIX_ace_nudge_subscribers`, `_follows`, `_consent_log`, `_suppression`), the options starting `ace_nudge_` and the scheduled events in place, so a later reactivation keeps its subscribers. There is no uninstall routine: drop the tables and options by hand if you want them gone, and think about whether you need to keep the consent log as evidence first.
