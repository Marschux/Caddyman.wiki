A route connects one or more hostnames to a service. Changing routes needs the right **Change routes and reload Caddy**.

## Add a route

**Add route** on the route list opens the form. Only type, hostname, target and TLS are open; everything else sits in folded sections, described in [[Route options]].

| Type | Target field | What Caddy does |
|---|---|---|
| Reverse proxy | `host:port`, or `https://host:port` if the service speaks TLS | Passes requests on to the service |
| Redirect | A plain `http://` or `https://` address without a query, and a status code | Sends visitors elsewhere; the path is kept |
| Static files | A directory inside the Caddy container | Serves the files in it |

For a reverse proxy you can paste an address straight from the browser: `http://` and a trailing slash are dropped, `https://` is kept because it tells Caddy to speak TLS to the service. A path after the address is refused; use "Paths to other targets" for that.

Redirect codes: **308** permanent and keeps the method, **301** permanent, **302** temporary.

**Save and reload Caddy** writes the file and reloads Caddy at once. If Caddy refuses, the file is taken back and the form shows Caddy's message. After saving a reverse proxy, Caddyman tries to reach the target once and warns if it does not answer yet; the route is saved anyway.

## The route file

Each route is one file in the sites directory, named after its first hostname, for example `pdf.home.example.caddy`. Its first line holds the form's values:

```
# caddyman {"type":"reverse_proxy","host":"pdf.home.example","port":"","tls":"acme_ca","upstream":"10.0.0.5:9005"}
pdf.home.example {
	import stepca
	reverse_proxy 10.0.0.5:9005
}
```

When the file opens, Caddyman builds the route again from that first line and compares the result with the file. Only if both are identical does the form open; otherwise you get the file as text. So a change made by hand is never overwritten without you seeing it.

## Edit as text

**Edit as text** in the form, or any file Caddyman did not write, opens a plain Caddyfile editor. What you save there goes to Caddy unchecked; if Caddy refuses it, the old file is put back.

## Adopt a hand-written file

Files without the first line show "By hand" in the route list. If Caddyman recognises the pattern, the list offers **Adopt** and the text editor shows **Adopt this route**: Caddyman adds the first line, and from then on the file opens in the form. A file that cannot be adopted names the reason in the list, for example an unknown line or more than one site block. It keeps working in Caddy and stays editable as text.

## Two people, one route

If the file changed on disk after you opened it, saving shows both versions side by side instead of overwriting. **Overwrite and reload Caddy** then saves yours knowingly.

## Switch off, maintenance, delete

- **Disable** in the route list comments the route out. Under [[Error pages]] you choose what a switched-off route does: answer nothing, or show the Maintenance page with status 503 while Caddy keeps renewing the certificate. **Enable** switches it back on.
- **Delete** removes the file and reloads Caddy. A route that leads to Caddyman itself asks again before it goes, since you would lock yourself out of that address.

## Renaming

Changing the first hostname renames the file. Every change, including renames, is listed under [[System#recent-changes]].
