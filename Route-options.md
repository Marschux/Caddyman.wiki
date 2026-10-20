Everything in the route form beyond type, hostname and target. The folded sections open closed every time; a value set inside them still counts.

## TLS

| Mode | Certificate from | Needs |
|---|---|---|
| Own ACME CA | Your CA, through the TLS snippet | A TLS snippet under [[Caddy settings]] |
| Caddy default | Let's Encrypt or ZeroSSL for public names | The name reachable from the internet on port 80 or 443 |
| Let's Encrypt over DNS | Let's Encrypt, proved over DNS | A DNS snippet and a Caddy with the provider's plugin; the name needs no access from the internet |
| Snippet from the base Caddyfile | Whatever that snippet sets up | Any snippet in the base Caddyfile, imported as it stands |
| Caddy internal CA | Caddy's own CA | Nothing; clients have to trust Caddy's root, and it is lost with Caddy's data directory |
| None | No certificate | Plain HTTP only (`http://` before the address) |

With several DNS snippets, **DNS provider** picks the one for the provider that holds this domain.

## Group

Groups only sort the route list. Manage them under **Manage groups**; see [[Route list]].

## More hostnames and port

- **More hostnames:** further names for the same target. Each gets a certificate of its own. Up to 20.
- **Wildcards:** `*.example.com` covers every name one level below. It needs Let's Encrypt over DNS, Caddy's internal CA, a snippet, or no TLS: no CA hands out a wildcard after a check over HTTP. The file is then called `wildcard.example.com.caddy`.
- **Port:** a port other than 80 or 443. It has to be published on the Caddy container as well.

## Access

- **Basic auth:** a username and a password of at least 8 characters in front of the service. Only the bcrypt hash is stored in the route file. Leave the password empty when editing to keep the current one.
- **Allowed networks:** up to 20 addresses or networks, one per field, or the word `private` for every private range. Everybody else gets a 403, before any login or redirect. Caddy has to see the visitor's real address: behind another proxy, set `trusted_proxies` in the base Caddyfile. The status page warns when that setting trusts too wide a range, because a client there could claim any address.
- **Ask for a single sign-on first:** imports the SSO snippet, a `forward_auth` to Authelia, Authentik or similar. Needs an SSO snippet under [[Caddy settings]].

## Target options

Only for a reverse proxy.

- **Send the target's own hostname as Host header:** for services that only answer under their own name.
- **Do not check the target's certificate:** for a self-signed `https://` target like Proxmox or a NAS. The connection stays encrypted, but unchecked.
- **Paths to other targets:** `/api/*` sends everything below `/api/` to a target of its own. The path is passed on unchanged. Up to 20; the longest path wins.

## Error pages, HSTS and log

- **Show Caddyman's error pages:** when Caddy cannot answer, for example while the target is down, it shows a page from [[Error pages]] with the same status code. Errors the service sends itself stay as they are.
- **Tell browsers to use HTTPS only (HSTS):** for a year, browsers refuse plain HTTP and certificate errors for this name. Only switch it on if every client trusts the certificate. Taking it off again does not reach browsers that already saw it; in Edge and Chrome, delete the name under `net-internals/#hsts`.
- **Write an access log for this route:** each request goes to `/var/log/caddy/access-<route>.log`, readable on the Logs page. Needs the log directory described in [[System#logs]].
