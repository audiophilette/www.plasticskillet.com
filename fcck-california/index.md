---
layout: default
title: F**K California
---
# Blocking Access to a Website by US State with Cloudflare

Cloudflare can do more than block traffic by country. Its rules language also lets you match the US state associated with a visitor's IP address.

For example, if you want your website to be unavailable to visitors from California, you can either block those requests outright or redirect visitors to a page explaining why the site is unavailable. You can also create a diagnostic endpoint that tells you exactly where Cloudflare thinks you're connecting from.

All three techniques can be implemented on Cloudflare's Free plan.

## Prerequisites

Your domain must be configured in Cloudflare, and the DNS records for the websites you want to restrict must be **Proxied** (the orange cloud).

For this example, I'm using the following hostnames:

- `plasticskillet.com`
- `www.plasticskillet.com`
- `books.plasticskillet.com`

The origin doesn't have to be hosted by Cloudflare. In this example, some of the hostnames point to GitHub Pages via CNAME records.

If a record is set to DNS only (the gray cloud), HTTP traffic goes directly to the origin rather than through Cloudflare, and the rules won't apply.

<!-- SCREENSHOT 1: Cloudflare DNS records showing orange-cloud proxy status.
     Suggested filename: images/cloudflare-dns-proxy.png -->

## Option 1: Block traffic from California outright

If you simply want Cloudflare to reject visitors from California:

1. Open your domain in the Cloudflare dashboard.
2. Navigate to **Security → Security rules**.
3. Select **Create rule → Custom rules**.
4. Open the expression editor and enter:

```text
(ip.src.country eq "US" and ip.src.region_code eq "CA")
```

5. Set the action to **Block** and deploy the rule.

The country check distinguishes US state abbreviations from region codes used elsewhere around the world.

Cloudflare also supports the full region name:

```text
(ip.src.country eq "US" and ip.src.region eq "California")
```

<!-- SCREENSHOT 2: WAF custom rule matching California with the Block action. -->

**Note:** If you're using the redirect method below instead, you generally don't need to deploy this WAF block rule as well. An indiscriminate block could prevent visitors from viewing the informational page.

## Option 2: Redirect California visitors to an informational page

I prefer to tell visitors why a site is unavailable rather than simply give them a generic access-denied error.

### 1. Create the informational page

Create a page on your website that explains that access is unavailable in California. For this example, the page is located at:

```text
https://www.plasticskillet.com/california_unavailable.html
```

A simple, self-contained HTML page works well. If you're restricting the entire domain, consider using inline CSS instead of loading separate stylesheets, scripts, or images from the same site: those requests may otherwise be redirected too.

<!-- SCREENSHOT 3: The "This site is not available in California" page. -->

### 2. Configure a redirect rule

In the Cloudflare dashboard:

1. Select your domain and navigate to **Rules → Redirect Rules**.
2. Create a new **Single Redirect**.
3. Give it a descriptive name, such as `Redirect California visitors`.
4. In the matching section, choose **Custom filter expression**.

<!-- SCREENSHOT 4: Redirect Rule creation screen with Custom filter expression selected. -->

Enter the following expression:

```text
(ip.src.country eq "US" and
 ip.src.region_code eq "CA" and
 not (
   http.host eq "www.plasticskillet.com" and
   http.request.uri.path eq "/california_unavailable.html"
 ))
```

This matches California visitors across all proxied hostnames in the zone, except the actual informational page.

**The exception is important:** without it, Cloudflare would redirect visitors to the informational page, which would then redirect them to itself, creating an infinite redirect loop.

Under **Then → URL redirect**, configure the following:

| Setting | Value |
| --- | --- |
| Type | Static |
| URL | `https://www.plasticskillet.com/california_unavailable.html` |
| Status code | 302 - Temporary Redirect |
| Preserve query string | No |

Deploy the rule.

<!-- SCREENSHOT 5: Completed California redirect rule, including expression and redirect destination. -->

I use a 302 redirect rather than a permanent 301 because the restriction depends on where a visitor is currently connecting from. A user might travel outside California or the restriction might change later.

### Restricting only a particular subdomain

If you only want to redirect visitors from a particular subdomain, explicitly match its hostname:

```text
(http.host eq "books.plasticskillet.com" and
 ip.src.country eq "US" and
 ip.src.region_code eq "CA")
```

Keep the same redirect destination on `www.plasticskillet.com`. Because the destination is outside the matched hostname, there's no redirect loop from this rule.

### Restricting multiple states

The same technique works for multiple states:

```text
(ip.src.country eq "US" and
 ip.src.region_code in {"CA" "NY" "NJ"} and
 not (
   http.host eq "www.plasticskillet.com" and
   http.request.uri.path eq "/california_unavailable.html"
 ))
```

Change the destination and the wording on your informational page accordingly.

## Creating a permanent geolocation diagnostic endpoint

How can you tell whether Cloudflare actually thinks you're connecting from California?

IP geolocation isn't always accurate, and a VPN provider's advertised server location doesn't necessarily agree with Cloudflare's classification. An easy way to troubleshoot this is to have Cloudflare add its geolocation data to the HTTP response headers.

Rather than adding debugging headers to every response on the site, I use an obscure, dedicated path:

```text
/geo_debug_catgirl_meow_meow
```

This path doesn't need to exist on your web server.

### 1. Create a Response Header Transform Rule

In the Cloudflare dashboard:

1. Navigate to **Rules → Overview**.
2. Select **Create rule → Response Header Transform Rule**.
3. Name it something like `Geolocation debug headers`.
4. Select the custom filter expression option.
5. Enter:

```text
(http.request.uri.path eq "/geo_debug_catgirl989")
```

<!-- SCREENSHOT 6: Rules Overview and the Response Header Transform Rule creation option. -->

Under **Modify response header**, add the following four headers. Select **Set dynamic** for each one, then enter the corresponding Rules language expression as its value.

| Header name | Operation | Value |
| --- | --- | --- |
| `X-Debug-Country` | Set dynamic | `ip.src.country` |
| `X-Debug-Region` | Set dynamic | `ip.src.region` |
| `X-Debug-Region-Code` | Set dynamic | `ip.src.region_code` |
| `X-Debug-City` | Set dynamic | `ip.src.city` |

Deploy the rule.

<!-- SCREENSHOT 7: Completed Response Header Transform Rule with the four dynamic headers. -->

### 2. Exempt the diagnostic endpoint from the redirect

Cloudflare evaluates URL redirects before response header transformations. If California visitors are immediately redirected, they won't reach the diagnostic endpoint.

Modify the original zone-wide redirect rule to include an exception for the debug path:

```text
(ip.src.country eq "US" and
 ip.src.region_code eq "CA" and
 http.request.uri.path ne "/geo_debug_catgirl989" and
 not (
   http.host eq "www.plasticskillet.com" and
   http.request.uri.path eq "/california_unavailable.html"
 ))
```

The exception for the notification page remains restricted to its actual hostname. The diagnostic path is exempt across all proxied hostnames.

If you deployed the WAF block from Option 1 instead, you'll also need to exempt the diagnostic path from that block if you want to test from California.

Make sure the debug path doesn't serve any actual restricted content on any of those hostnames. You want a nonexistent path or a harmless page.

<!-- SCREENSHOT 8: Updated redirect expression showing the debug path exception. -->

### 3. Test from the command line

Run the following command:

```bash
curl -sS -D - -o /dev/null \
  https://books.plasticskillet.com/geo_debug_catgirl989 | grep -i '^x-debug-'
```

From a California connection, the output might look like this:

```text
x-debug-country: US
x-debug-region: California
x-debug-region-code: CA
x-debug-city: Los Angeles
```

From a Texas connection, it might look like this:

```text
x-debug-country: US
x-debug-region: Texas
x-debug-region-code: TX
x-debug-city: Dallas
```

The city and region reflect IP geolocation, not GPS coordinates or necessarily your actual physical location.

A 404 response is perfectly fine as long as the debug headers are present. The example sends a normal GET request and discards the response body.

<!-- SCREENSHOT 9: Terminal output showing the geolocation debug headers. -->

## Verifying that the redirect works

Connect from a California IP address (for example, through a VPN configured to use a California endpoint) and check the diagnostic headers first.

Once you've confirmed that Cloudflare reports `US` and `CA`, test your normal website:

```bash
curl -sSI https://books.plasticskillet.com/
```

You should see a response similar to:

```text
HTTP/2 302
location: https://www.plasticskillet.com/california_unavailable.html
```

Next, test the notification page itself. It should load without redirecting to itself.

```bash
curl -sSI https://www.plasticskillet.com/california_unavailable.html
```

Finally, disconnect from the California VPN and repeat the test. If your ordinary IP address is classified outside California, the regular website should be accessible again.

<!-- SCREENSHOT 10: Successful California redirect and an ordinary request from outside California. -->

## Troubleshooting

If the redirect doesn't work:

- **Verify the VPN configuration.** Make sure the test client's traffic is actually going through the VPN, including IPv6 if applicable.
- **Check the debug headers.** They reveal whether the visitor's country and region match the rule.
- **Verify the orange cloud.** Every hostname you want to protect must be proxied through Cloudflare.
- **Check rule priority.** Cloudflare uses the first matching Single Redirect. Make sure an earlier redirect rule isn't taking precedence.
- **Check the destination URL and exceptions.** A notification page that redirects to itself creates a loop. Separate assets may require exceptions or inline replacements.
- **Use the Rule simulator.** If available in your dashboard, try **Rules → Rule simulator** and simulate a request from California. It can show which rules apply and in what order.
- **Check for alternate access paths.** A directly reachable origin or other hostname that serves the same content may bypass the restriction.

## Limitations

This is IP-based geolocation, not proof of residency. IP databases are imperfect, particularly with mobile networks, corporate proxies, and VPNs.

The diagnostic headers disclose Cloudflare's location classification for the visitor's own request. Keeping them on a dedicated path avoids adding unnecessary headers to every response. The obscure path is a convenience, not an authentication mechanism.

Also, this implementation only controls HTTP/HTTPS traffic that passes through Cloudflare. It is not a guarantee that a visitor is physically located in a particular state or that the site satisfies any specific legal requirements.

## Cloudflare documentation

- [Proxy status](https://developers.cloudflare.com/dns/proxy-status/)
- [WAF custom rules](https://developers.cloudflare.com/waf/custom-rules/)
- [Region code field](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/ip.src.region_code/)
- [Single Redirects](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/)
- [Create a response header transform rule](https://developers.cloudflare.com/rules/transform/response-header-modification/create-dashboard/)
- [Rules simulator](https://developers.cloudflare.com/rules/simulator/)
