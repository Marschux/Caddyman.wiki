Settings → Caddy holds the connection to the one Caddy this Caddyman manages. It needs the right **Settings: Caddy**.

That right is control over Caddy itself: with "Network only" it edits the base Caddyfile that Caddy runs and chooses where the configuration goes. Give it only to accounts you would trust with Caddy.

## Fields

| Field | Meaning |
|---|---|
| Admin API | The site in front of Caddy's admin API, for example `http://caddy:2020` on a shared Docker network or `https://admin.home.example`. |
| Admin API username and password | The basic auth login of that site. The password is stored encrypted with `CADDYMAN_SECRET_KEY`. Leave it empty to keep the stored one. |
| CA certificate of the admin API | Only for an `https://` address with a certificate from your own CA. See below. |
| Where Caddy reaches Caddyman | The address Caddy uses for [[Error pages]] and for the route to Caddyman. On the same Docker network that is `caddyman:5052`, otherwise this machine's address and port. Changing it rewrites every route that uses it. |
| Base Caddyfile, Sites directory | *Shared files:* the paths inside the container, the same as in the Caddy container. |
| Base Caddyfile (text) | *Network only:* everything that is not a route, including the admin API site. |
| TLS snippet | The name of the snippet that points at your own ACME CA, for the TLS mode "Own ACME CA". |
| DNS snippets | Snippets with `tls { dns ... }`, one per DNS provider, separated by spaces. |
| SSO snippet | The snippet with the `forward_auth` of your login service. |
| Root CA source | Where your root certificate can be downloaded, for the [[Root CA]] page. Empty means Caddy's internal CA. |

## Snippets

A snippet is a named block in the base Caddyfile that routes can import:

```
(stepca) {
	tls {
		ca https://ca.home.example:9001/acme/acme/directory
		ca_root /etc/caddy/root_ca.crt
	}
}
```

Caddyman only imports snippets; it never writes them. Each one has to stand **above** the line `import /etc/caddy/sites/*.caddy`, or the routes cannot use it. The status page checks that each named snippet exists and stands in the right place. A full example with log, CA, DNS and SSO snippets is in [`docker/Caddyfile.example`](https://github.com/Marschux/Caddyman/blob/main/docker/Caddyfile.example).

## DNS providers

The TLS mode "Let's Encrypt over DNS" needs a Caddy built with the plugin of your DNS provider. Below the DNS snippets field, **What Caddy needs for it, by provider** shows for each listed provider the Dockerfile for Caddy, the variables for its compose file and the snippet. Listed are Cloudflare, deSEC, DigitalOcean, Duck DNS, Gandi, Hetzner, INWX, IONOS, Namecheap, netcup and OVH; others are at [github.com/caddy-dns](https://github.com/caddy-dns).

The status page asks Caddy whether it understands each DNS snippet. "Module not registered" means the plugin is missing from that Caddy.

## The CA of an https admin API

A container does not know your own CA. For an `https://` admin address, Caddyman fetches the CA when you save and remembers it, if the admin site's certificate goes back to it. This is trust on first use, so the status page shows the check code of what was remembered: compare it with the one on the [[Root CA]] page. To skip the fetch entirely, paste the CA into the field yourself.

The stored password is only ever sent to a server that shows that CA. Trusting a different or an additional CA, or emptying the field, needs the admin API password typed again. A remembered CA that holds no readable certificate trusts nobody; the status page then shows "CA of the admin API is remembered" as missing.

## Disconnect

**Disconnect this Caddy** brings the setup dialog back, for example to switch layouts. It needs the rights Settings: Caddy and Change routes.

- *Shared files:* Caddy, its Caddyfile and the route files stay untouched.
- *Network only:* Caddyman deletes its copies of the base Caddyfile and the route files. Download a backup first if you want to keep them. Caddy keeps running what it has.
