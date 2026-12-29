# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin) VPNDetection nginx Module

[![release](https://img.shields.io/github/v/release/vpndetection-io/nginx-plugin)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/vpndetection-io/nginx-plugin)](LICENSE)

Refuse visitors who come through Tor, a VPN or a proxy in nginx itself, or let them in and tell the app behind it what they came through. nginx runs the module as [njs](https://nginx.org/en/docs/njs/), its own JavaScript, so there's nothing to compile and the app can stay as it is.

It asks the [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin) API about each new visitor. If no visitor's address may leave your server, [read our databases from nginx](https://docs.vpndetection.io/integrations/nginx?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin) instead.

## Getting Started

Say you run a photo contest, and somebody opens it through Tor to give their own picture a ninth vote. With this in place nginx turns them away, and the contest never hears about it:

> This site doesn't accept connections through Tor. Turn it off and reload the page.

1. [Sign up](https://app.vpndetection.io/auth/signup?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin) and copy your key from the console. It's free, without a card, and enough to recognize VPNs, Tor and privacy relays.
2. Install nginx's JavaScript module. It's `nginx-module-njs` in nginx's own packages, and already in its Docker image. If your nginx came from Debian or Ubuntu, [the steps differ a little](#on-debians-or-ubuntus-nginx).
3. Put this module's files where nginx can read them:

```bash
sudo mkdir -p /etc/nginx/vpndetection
curl -fsSL https://github.com/vpndetection-io/nginx-plugin/releases/latest/download/vpndetection-nginx.tar.gz |
  sudo tar -xz -C /etc/nginx/vpndetection
```

4. Add it to `nginx.conf`. This is a whole one, to take the lines from:

```nginx
load_module modules/ngx_http_js_module.so;

events {}

http {
    resolver 1.1.1.1 8.8.8.8;
    resolver_timeout 3s;
    js_engine qjs;
    include /etc/nginx/vpndetection/vpndetection.conf;

    js_var $vpndetection_api_key "YOUR_API_KEY";
    js_var $vpndetection_block "tor";

    server {
        listen 80;
        server_name contest.example.com;

        location / {
            js_access vpndetection.access;
            include /etc/nginx/vpndetection/proxy.conf;
            proxy_set_header Host $host;
            proxy_pass http://127.0.0.1:3000;
        }
    }
}
```

5. Test it and load it with `sudo nginx -t && sudo nginx -s reload`, then open the site in Tor Browser.

nginx needs the `resolver` to find our API. Your own network's DNS server does as well as the public ones above. Move the line with your key to a file that only root can read, and `include` that file.

A location without `js_access` checks nobody. If it leads to the same app, give it the `proxy.conf` line all the same, because that file throws away any `X-VPNDetection-` header that a visitor wrote themselves.

### On Debian's or Ubuntu's nginx

`sudo apt install libnginx-mod-http-js` gets you an older njs that has no `js_access`, and `auth_request` does the job there. Leave out the `load_module` and `js_engine` lines, and write the server like this:

```nginx
    server {
        listen 80;
        server_name contest.example.com;
        include /etc/nginx/vpndetection/auth.conf;

        location / {
            auth_request /vpndetection/check;
            include /etc/nginx/vpndetection/proxy.conf;
            proxy_set_header Host $host;
            proxy_pass http://127.0.0.1:3000;
        }
    }
```

Two things to avoid on this route. A setting changed with `set` in the `server` block doesn't hold, so change it in a location. And `satisfy any` would let whoever passes the check skip the password you ask for there.

## Make sure it sees the visitor

Behind a load balancer or a CDN, every visitor has that proxy's address until nginx is told otherwise. Name the proxy's ranges in the `server` block, and nginx takes the visitor's address from the header it sends:

```nginx
    set_real_ip_from 10.0.0.0/8;
    real_ip_header X-Forwarded-For;
    real_ip_recursive on;
```

Name only ranges that belong to your proxy, since anyone else in them can claim any address. [Other proxies and CDNs](https://docs.vpndetection.io/get-started/visitor-address?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin) each have a header of their own.

## Let them in, and ask for more

Plenty of people are on a VPN all day, and some of them have a favorite picture too. The app can ask those for an email code before their vote counts, since every request reaches it with the answer in its headers. In Python:

```python
def what_to_do(headers):
    if headers.get("X-VPNDetection-Error"):
        return "allow"  # no answer came
    if headers.get("X-VPNDetection-Relay") == "1":
        return "allow"  # iCloud Private Relay: an iPhone, most often
    if headers.get("X-VPNDetection-VPN") == "1":
        return "ask"  # for a code sent by email
    return "allow"
```

For PHP and anything else behind `fastcgi_pass`, put `include /etc/nginx/vpndetection/fastcgi.conf;` beside your `include fastcgi_params;` instead of the `proxy.conf` line. Write the whole path, since nginx has a `fastcgi.conf` of its own that knows nothing of these. The first header is then `$_SERVER['HTTP_X_VPNDETECTION_ERROR']`, and the others follow it.

## Stricter at the login page

The judges sign in at `/login`, and none of them has a reason to do it from a rented server. A location takes rules of its own with `set`:

```nginx
        location /login {
            set $vpndetection_block "tor vpn hosting";
            js_access vpndetection.access;
            include /etc/nginx/vpndetection/proxy.conf;
            proxy_set_header Host $host;
            proxy_pass http://127.0.0.1:3000;
        }
```

Use `set` here and never a second `js_var`, which would change the setting everywhere: nginx keeps the last one it reads. Where a location has `satisfy any` and a password, the password is still asked for after `js_access`.

## Read the visitor

A header is there when its answer is known and missing when it isn't, so a missing `X-VPNDetection-Hosting` means that nobody looked, never that the visitor is at home. What a visitor sends under these names doesn't get through, as long as `underscores_in_headers` and `ignore_invalid_headers` stay as nginx has them. The variables work in a log format or a `map` of your own.

| Header | Variable | Example | What it says |
| --- | --- | --- | --- |
| `X-VPNDetection-VPN` | `$vpndetection_vpn` | `1` | `1` for a VPN, `0` for none |
| `X-VPNDetection-VPN-Provider` | `$vpndetection_vpn_provider` | `mullvad` | which VPN service, if that's known |
| `X-VPNDetection-Tor` | `$vpndetection_tor` | `0` | `1` for a Tor node |
| `X-VPNDetection-Proxy` | `$vpndetection_proxy` | `0` | `1` for a public, residential, mobile, datacenter or ISP proxy |
| `X-VPNDetection-Relay` | `$vpndetection_relay` | `0` | `1` for iCloud Private Relay or a company gateway |
| `X-VPNDetection-Hosting` | `$vpndetection_hosting` | `1` | `1` for a server at a hosting or cloud provider |
| `X-VPNDetection-Country` | `$vpndetection_country` | `NL` | the address's country, in two letters |
| `X-VPNDetection-City` | `$vpndetection_city` | `Amsterdam` | its city, in UTF-8 |
| `X-VPNDetection-ASN` | `$vpndetection_asn` | `39351` | the number of the network it's on |
| `X-VPNDetection-AS-Name` | `$vpndetection_as_name` | `31173 Services AB` | who runs that network |
| `X-VPNDetection-Network-Type` | `$vpndetection_network_type` | `hosting` | `isp`, `hosting`, `business`, `education` or `government` |
| `X-VPNDetection-Company` | `$vpndetection_company` | `31173 Services Netherlands` | the company that uses the address |
| `X-VPNDetection-Company-Domain` | `$vpndetection_company_domain` | `31173.se` | that company's domain |
| `X-VPNDetection-Company-Type` | `$vpndetection_company_type` | `business` | what kind of company it is |
| `X-VPNDetection-Matched` | `$vpndetection_matched` | `vpn,hosting` | which of your rules the visitor met |
| `X-VPNDetection-Error` | `$vpndetection_error` | `quota_exceeded` | why no answer came |

## Signals

What `$vpndetection_block` can name, with commas or spaces between:

| Signal | Who it refuses | Answered for |
| --- | --- | --- |
| `vpn` | people on a VPN, a company's or their own included | a free key |
| `tor` | Tor users | a free key |
| `relay` | iPhone and Mac users with iCloud Private Relay, and staff behind a company gateway | a free key |
| `hosting` | servers and the scripts that run on them | a paid plan |
| `pubproxy` | users of the open proxies anyone can find in a list | a paid plan that includes it |
| `resproxy` | whoever rents a home connection as a proxy, and the household it belongs to | a paid plan that includes it |
| `mobproxy` | the same on a phone network, where one address holds a crowd | a paid plan that includes it |
| `dcproxy` | users of proxies that run in datacenters | a paid plan that includes it |
| `ispproxy` | users of proxies on an internet provider's addresses | a paid plan that includes it |
| `smtp` | addresses that run a mail server | a paid plan that includes it |

Name one that your key doesn't answer and it never matches, which nginx's error log tells you once an hour. The [pricing page](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin) lists what each plan answers.

Two kinds of visitor are spared. **Someone on a privacy relay is never refused for `hosting` or a proxy signal**: many of its addresses are also on hosting networks or in proxy pools, and those rules would refuse iPhone users by the thousand. `vpn` still counts, for the few company gateways that share an address with a VPN service. **A crawler whose operator vouches for its address is never refused**, if your plan answers that. If it doesn't, put the ranges that Google and Bing publish in `$vpndetection_allow_ips` before you name `hosting`, or your pages drop out of search.

## Settings

Each goes in the `http` block once, as a `js_var`:

| Variable | At first | What it's for |
| --- | --- | --- |
| `$vpndetection_api_key` | | your key |
| `$vpndetection_block` | | the signals to refuse, from the table above |
| `$vpndetection_action` | `block` | `log` lets everyone in and only names what matched, a good first week |
| `$vpndetection_allow_ips` | | addresses and ranges to leave alone, such as your office; they're never looked up |
| `$vpndetection_block_countries` | | countries to refuse, as `CU IR KP` |
| `$vpndetection_allow_countries` | | the only countries to let in; use this one or the one above |
| `$vpndetection_block_asns` | | networks to refuse, as `AS64500` |
| `$vpndetection_block_companies` | | companies to refuse by domain or full name, with semicolons between |
| `$vpndetection_block_message` | | your own sentence for the page a visitor your rules refuse reads |
| `$vpndetection_fail_closed` | `off` | `on` refuses everybody while no answer comes |
| `$vpndetection_forward` | `on` | `off` sends the app only `Matched` and `Error` |
| `$vpndetection_cache_ttl` | `3600` | how many seconds an answer is kept, a day at most |

A country rule needs `vpn` next to it, or a VPN gets people round it. If a setting is wrong, nobody is checked until you fix it, and the error log says which one.

## When no answer comes

People get in unchecked, with the reason in `X-VPNDetection-Error`: the API was slow, your key was refused, or your [quota](https://docs.vpndetection.io/api/rate-limits?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin#past-your-quota) is used up. Connecting may take 2.5 seconds and so may the answer, which is `js_fetch_timeout` in `vpndetection.conf`. After three failures in a row nginx stops asking for half a minute, so an outage slows a few visitors down and not everyone.

An address is looked up once an hour, however many of nginx's workers it reaches and however many requests arrive at once. Only while the API takes more than a second does the next request in line ask again. With nginx's own packages, `js_fetch_keepalive 8;` in the `http` block saves each lookup a new connection.

## What leaves your server

The visitor's IP address, with your key, goes to `https://api.vpndetection.io`. Private addresses and the ones you allow never do, and neither does anything else about the visitor or their request.

## Working on the module

`node --test 'test/*.test.mjs'` tries the rules, and `bash scripts/e2e.sh` runs the module in Docker, in nginx's own image and in Debian's and Ubuntu's packages.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=nginx-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
