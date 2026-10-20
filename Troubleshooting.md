Start with the status page: most problems show up there with the line to add.

## Caddy rejected the route

The form shows Caddy's own message, and the file was put back. Common causes:

- A snippet the route imports does not exist, or stands below `import /etc/caddy/sites/*.caddy`.
- A DNS snippet for a Caddy built without that provider's plugin ("module not registered").
- Two routes claim the same hostname.

## A route has no certificate

The route list says "No certificate". Caddy's log on the Logs page says why. Typical reasons:

- *Own ACME CA:* the CA cannot reach the name on port 80 or 443 to check it. The CA has to resolve the name to Caddy.
- *Caddy default:* the name is not public, or ports 80 and 443 are not reachable from the internet. Use the DNS challenge instead.
- *Wildcard:* only the DNS challenge, Caddy's internal CA or a snippet can issue one.

## "Issued by Caddy's internal CA instead of your ACME CA"

The route asks for your CA, but Caddy serves a certificate from its own. Usually the CA was unreachable when Caddy tried; check "ACME CA answers" on the status page and Caddy's log.

## A target is "Not reachable"

Caddyman could not open a connection to the target from its own container. A name without a dot, like a container name, only resolves where Caddy runs; if Caddyman is in another Docker network, it cannot check it. The route list repeats the check in the background; reload once the service is up.

## Routes are gone after Caddy restarted

With "Network only", Caddy has to run with `caddy run --resume`. Otherwise it starts from its file, without the routes. Fix the start command, then press **Reload Caddy** on the status page.

## A change to the base Caddyfile does not show

Mounted as a single file, the Caddyfile can stay stale inside a container when an editor replaces the file instead of writing into it. Restart both containers. The status page also keeps its results for 10 seconds.

## Allowed networks block everybody

Caddy sees the address of the proxy in front of it, not the visitor's. Set `trusted_proxies` in the base Caddyfile for that proxy only.

## Basic auth stops asking for a login

Error pages on a route never replace 401 for this reason. If a hand-written `handle_errors` block does, the login prompt gets lost.

## Locked out

- **Forgot the password:** use "Forgot password" on the login page, once mail is set up, or ask an account with Manage users.
- **Locked out for good:** delete `auth.json` from the data volume and restart. The setup page returns with a new token in the log. That removes every account.
- **Only answer over HTTPS and the route is broken:** start once with `CADDYMAN_RESET_HTTPS_ONLY=true`. Port 5052 is the way back in.
- **Two-factor phone lost:** use a recovery code, or ask an account with Manage users to switch it off for you.

## "Admin API password is readable" is missing

`CADDYMAN_SECRET_KEY` changed since the password was saved. Type the admin API password again under Settings → Caddy, and the mail password under Settings → SMTP.
