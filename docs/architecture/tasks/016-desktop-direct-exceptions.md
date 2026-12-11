---
id: 016
title: Names on the home domain that are hosted elsewhere go through the desktop's egress proxy
status: done
depends_on: [013, 014]
---

## Goal
From a desktop, a name on `DOMAIN` that is hosted outside the Umbrel (a site on Cloudflare Workers, say `site.DOMAIN`) loads through the slot's Squid like any public site, while every other `DOMAIN` name still goes straight to Traefik.

## Files
- `desktop/root/usr/local/bin/egress-pac-url` (new, executable): prints the PAC script as a `data:` URL
- `desktop/root/etc/chromium.d/90-egress` (existing): PAC script instead of `--proxy-server` and a bypass list; `EXCLUDE` rules
- `desktop/root/custom-cont-init.d/10-egress-policy` (existing): mandatory `pac_script` policy
- `vyrmy-desktop-1/docker-compose.yml`, `vyrmy-desktop-2/docker-compose.yml` (existing): optional `env_file` for `EGRESS_DIRECT_EXCEPT`
- `vyrmy-desktop-1/umbrel-app.yml`, `vyrmy-desktop-2/umbrel-app.yml` (existing): release notes
- `.github/workflows/desktop.yml` (existing): smoke test for the helper
- `sync/tests/test_desktop_slots.py` (existing)
- `docs/architecture/ARCHITECTURE.md` (existing): decision 18, Contracts "Desktop slot"

## Contract
`EGRESS_DIRECT_EXCEPT`: space-separated names on `EGRESS_DIRECT_DOMAIN`, read from `${APP_DATA_DIR}/data/egress.env` through `env_file` with `required: false`. The names live only on the Umbrel, because this repo is public; the compose file never lists them.

`egress-pac-url` lower-cases the names, refuses (exit 1, nothing on stdout) an empty proxy or domain and any value with characters outside `[a-z0-9.-]` (`[A-Za-z0-9.:-]` for the proxy's host and port), and prints `data:application/x-ns-proxy-autoconfig;base64,<script>`, where the script is:

```js
function FindProxyForURL(url, host) {
  if (host == "site.bebitwise.dev") return "PROXY 10.31.1.3:3128";
  if (host == "bebitwise.dev" || dnsDomainIs(host, ".bebitwise.dev")) return "DIRECT";
  return "PROXY 10.31.1.3:3128";
}
```

With `EGRESS_PROXY`, `EGRESS_DIRECT_DOMAIN` and `EGRESS_DIRECT_HOST` set, `90-egress` adds `--proxy-pac-url=<that URL>` and `--host-resolver-rules=MAP *.DOMAIN HOST, MAP DOMAIN HOST, EXCLUDE <each exception>`. If the helper refuses, it adds only `--proxy-server=$EGRESS_PROXY`, so every name, the home domain included, goes to Squid, which refuses the private ones. With `EGRESS_DIRECT_DOMAIN` set, `10-egress-policy` writes `ProxySettings` `{ProxyMode: pac_script, ProxyPacUrl: <that URL>, ProxyPacMandatory: true}`, and no policy when the helper refuses. Without a domain it keeps `fixed_servers`.

## Steps
1. Confirm in Chromium that the bypass list cannot exclude one name and that a PAC script can.
2. Add the helper, switch both scripts to it, add the variable to the slots.
3. Check flags alone, the policy alone and a broken PAC script in Chromium against a stand-in proxy and Traefik.

## Acceptance
- With the old flags, an excepted name reaches Traefik; with the new ones it reaches the proxy as `CONNECT <name>:443`.
- `jellyfin.bebitwise.dev` and `bebitwise.dev` still reach Traefik with no proxy line; public sites still reach the proxy.
- A PAC script that fails to parse blocks every request with `ERR_MANDATORY_PROXY_CONFIGURATION_FAILED`.
- On the Umbrel, after the pinned image ships and the owner writes `data/egress.env` and restarts the slot: the desktop opens the excepted site and `https://jellyfin.bebitwise.dev`, and Squid's log has no refusal for either. Without the file the slot starts as before.

## Tests
`test_desktop_slots.py`: each slot reads the optional `data/egress.env` and lists no names itself; the helper's exact script, lower-casing included; refusals for a missing proxy or domain and for a quote in any value. The CI smoke test runs the helper in the built image.

## Out of scope
UniFi DNS (it has no wildcard, so such names already resolve publicly on the LAN), Signal (its proxy covers everything), Traefik and Edge.

## Results (11 December 2026, local)
The excepted name was the real one, written `<site>` here. Playwright's Chromium (headless shell for the flag cases, Chrome for Testing for the policy cases), a stand-in proxy on `127.0.0.2:3128` that logs `CONNECT` lines and a stand-in Traefik on `127.0.0.3:443` that logs the TLS SNI. `.dev` is HSTS-preloaded, so every request was HTTPS.

- Old flags: `jellyfin`, the apex and `<site>` all reached Traefik; `example.com` reached the proxy.
- Bypass list `bebitwise.dev;*.bebitwise.dev;-<site>.bebitwise.dev`: no change, `<site>` still reached Traefik.
- New `90-egress` flags: `jellyfin` and the apex reached Traefik; `<site>` (any case) and `example.com` reached the proxy.
- Managed policy from `10-egress-policy` with only the resolver flag on the command line: the same split.
- Policy with a PAC body that is not JavaScript: mandatory gave `ERR_MANDATORY_PROXY_CONFIGURATION_FAILED` and nothing reached either stand-in; without `ProxyPacMandatory` the request fell back to direct and reached Traefik.
- Helper refused a quote in the exception list, and `90-egress` then fell back to `--proxy-server` only: every name, the home domain included, went to the proxy.
- `10-egress-policy` without a domain still writes `fixed_servers`.

Left for the Umbrel: the last Acceptance item, once CI pins the new image.
