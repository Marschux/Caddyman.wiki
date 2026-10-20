The start page lists every route Caddy reads, one row each. Every account can see it; changing anything needs the right **Change routes and reload Caddy**.

## Columns

| Column | Shows |
|---|---|
| Host | The first hostname, linked to the site. Further names fold away behind "+N". |
| Type | Reverse proxy, Redirect or Static files. For a file Caddyman did not write: its file name. |
| Target | Where requests go, with paths to other targets folded behind "N paths". "Not reachable" when the target does not answer. A file Caddyman did not write shows "By hand" here, or why it cannot be adopted. |
| Access | Any, the one allowed network, or "N networks" that unfold. |
| Options | SSO, Auth (basic auth), Host (Host header), No verify, HSTS, Pages (error pages), Log. Hover for the long name; Log opens the route's access log. |
| TLS | The certificate Caddy really serves, and the TLS mode under it. |

## Certificate status

For every name, Caddyman asks Caddy for the certificate it serves, the way a browser would, and shows how long it has left. Hover for the issuer and the exact expiry.

- **No certificate:** Caddy has not obtained one yet. Its log says why.
- **Issued by Caddy's internal CA instead of your ACME CA:** a route on "Own ACME CA" that quietly fell back. Shown as a warning.
- **Expired**, or **Not checked** when Caddy could not be reached for the handshake.

The checks run side by side. The list shows what they found before right away and repeats them in the background, so a fix shows on the next reload. It only waits, for at most a few seconds, for a check it has never run, such as one for a route just added. Good results are kept for a minute, bad ones for 15 seconds.

## Search and filters

The search field filters as you type, over every column and the group name.

- **Problems:** what does not work. A target that does not answer, a certificate that is missing, expired or from the wrong CA, and a route made with "Own ACME CA" whose TLS snippet is no longer set.
- **To do:** what Caddy runs fine but is left to do in Caddyman. Files to adopt or that cannot be adopted, routes switched off or in maintenance, and routes whose TLS snippet the settings do not name.
- **No groups:** one flat list, sortable by any column.

With both Problems and To do ticked, a row shows if it is either. Click a column title to sort; within groups, each group is sorted on its own.

## Groups

Groups only sort the list; they share no settings. A route gets its group in its form.

- Each group title shows how many of its routes match the search and filters. Click it to fold the group away.
- The arrow above the list, next to the total, folds every group or opens them all again.
- Your browser remembers which groups are folded and whether "No groups" is ticked.

**Add group** opens the group page (right **Groups**), where groups are added, renamed and deleted. Renaming or deleting a group rewrites its route files and reloads Caddy; deleting keeps the routes, without a group.
