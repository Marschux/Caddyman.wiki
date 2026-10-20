When Caddy cannot answer, for example because the service behind a route is down, it normally sends an empty page. Caddyman can send a proper one instead. The tab **Error pages** needs the right **Error pages**.

## Designs and texts

The list on the left has one entry per page: 400, 403, 404, 405, 500, 502, 503 and 504, plus **Blocked** and **Maintenance**. For each you pick one of twelve designs (Caddyman, Ghost, Terminal, Connection, Minimal, Unicorn, Space, Gaming, Forest, Synthwave, Ocean, Paper), and optionally your own title and text. **Use this design for every error** applies the design to all pages at once. **Open the page** shows it as visitors see it.

**When each page comes up** at the bottom explains each code in a sentence.

## On a route

Tick **Show Caddyman's error pages** in the form of a route (see [[Route options]]). When Caddy cannot answer, it fetches the page from Caddyman and sends it with the same status code. Errors the service sends itself stay as they are.

Caddy fetches the pages from the address under Settings → Caddy, "Where Caddy reaches Caddyman". The pages are served without a login at `/error/<code>`, for any request method, because they are shown to visitors of other sites.

401 is left out on purpose: the answer to it has to carry the request for a login, which would be lost, and basic auth would stop asking.

## Switched off routes

What a route does after **Disable** in the route list:

- **Answer nothing:** Caddy forgets the name until the route is on again.
- **Show the Maintenance page:** status 503 with the Maintenance page. Caddy keeps the name and keeps renewing its certificate. Basic auth and single sign-on of the route rest meanwhile.

Changing this rewrites every switched-off route and reloads Caddy.

## For a DNS blocker

A DNS blocker such as Technitium or Pi-hole can point blocked names at Caddy. **Answer unknown names** adds a route `catch-all.caddy` that answers every name no other route knows with the **Blocked** page. In Technitium, choose the blocking type "Custom Address" and enter the IP address of Caddy's machine.

This works for plain HTTP only. For `https://` the browser shows its own certificate error, since nobody can issue a certificate for every name. The route does not appear in the route list; it is switched on and off only here.
