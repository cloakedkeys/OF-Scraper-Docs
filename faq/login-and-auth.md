# Login & Auth

## Trouble logging in

* Check the formatting of `auth.json` (see [Auth](../getting-started/auth.md)).
* Use `--auth-fail` to make a run quit on an auth error instead of prompting again.
* Try changing `dynamic-mode-default` (see [Advanced config options](../getting-started/config-options/options/advanced-config-options.md)).

***

## "Double check auth info"

* Copy every value (`sess`, `auth_id`, `x-bc`, `user_agent`) again from the same browser while you're logged in to OnlyFans. They expire when you log out.
* `user_agent` must match that browser exactly.
* Make sure you're on the latest version of this fork.

***

## "No accounts found during scan"

Usually an auth problem, so check the answer above first. Then check you have an active subscription to the creator, and that you aren't filtering it out with options like `--expired-subscription`.

***

## Status Down

This usually means your authentication details are wrong, or you've been signed out of OnlyFans.

***

## Downloads fail with 403 after a reconnect or VPN switch

OnlyFans download links are signed for the IP that fetched them. From 3.16.11, a link rejected with a 403 is fetched again and the download resumes from its `.part` file; 3.16.12 extends this to stories, highlights, and DRM video. Update if every remaining download fails after your IP changes.

### Still getting 403s

If photos and regular videos download fine and only protected (DRM) videos fail, see [Only protected videos fail](../cdm-options/cdm-issues.md#only-protected-videos-fail).

If downloads keep failing with `link was rejected (403)` or `AccessDenied`:

1. Run `ofscraper doctor --online`. If the login and subscriptions pass, your auth and setup are fine, and the 403s come from the network the requests go through.
2. Then check that network:
   * **VPN:** try another server or country, or turn the VPN off. Some VPN addresses are refused.
   * **VPS or server:** a connection that switches between IPv4 and IPv6 changes your IP between requests, so signed links are rejected. Make the machine use one of them, or run the scraper on your own computer to compare.
   * **Internet provider:** some providers interfere with the downloads. Try another network, such as a phone hotspot, to tell.
