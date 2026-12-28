# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.1 - 2026-12-28

### Fixes

- Ask a visitor who couldn't be looked up to try again in a minute. With `$vpndetection_fail_closed` on, they read your `$vpndetection_block_message`, which may tell them to turn off a VPN they don't have ([`a4f6cb6`](https://github.com/vpndetection-io/nginx-plugin/commit/a4f6cb675e2ffe3a18e400a79349bbb672ee9783))

## 1.0.0 - 2026-12-26

### Features

- Refuse visitors who come through Tor, a VPN or a proxy in nginx itself, or let them in and tell the app what they came through ([`4719403`](https://github.com/vpndetection-io/nginx-plugin/commit/471940356c56a73e952756546896e661b23e918a))
