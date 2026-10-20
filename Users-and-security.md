## Accounts and rights

Settings → Users lists every account with its rights and whether two-factor login is on. Only accounts with **Manage users** see it; there is no self-registration.

| Right | Allows |
|---|---|
| Change routes and reload Caddy | Add, edit, switch off and delete routes; reload Caddy |
| Groups | Add, rename and delete groups |
| Error pages | Designs, texts and the behaviour of switched-off routes |
| Root CA page | The Root CA tab with check codes |
| Backup and import | Download and import backups (together with Change routes) |
| Logs | Read and download Caddy's logs |
| Settings: Caddy | The connection to Caddy; see [[Caddy settings]] |
| Settings: General | Time zone, two-factor requirement, root CA switches, HTTPS only |
| Settings: SMTP | The mail server (together with Manage users) |
| Settings: Alerts | Which alerts go out |
| Manage users | Accounts and their rights |

An account without any right sees the route list, the status page, recent changes and its own profile. Nobody can remove their own right to manage users or delete their own account, so one manager always remains.

**Add user** takes a username (fixed afterwards), an optional name and email, the rights and a password. With mail set up, leave the password empty: the account gets an invitation link, valid for a day and once, and sets its own password.

## Your profile

Click your name at the top right. There you change your name, email and password, switch on two-factor login, and tick **Mail me alerts**. A new password logs the account out everywhere else. The sun or moon button next to your name switches between the dark and the light look, per account.

## Two-factor login

In the profile, **Set up** shows a QR code for an authenticator app. After confirming with a code, Caddyman shows recovery codes once; each works once in place of a code. Keep them safe.

Someone who lost both phone and recovery codes can have two-factor login switched off by a user manager in their account. Under Settings → General, **Require two-factor login for every account** sends every account without one to its profile until it has set it up, yours included.

## Logins and sessions

- A session lasts a week. Logging out, or a new password, ends every session of that account.
- After repeated wrong passwords, logins from that address and for that username pause for a while. Wrong two-factor codes count per account, and the pause grows up to an hour.
- Forms sent from another site are refused.

## SMTP

Settings → SMTP sets up mail for password resets, invitations and alerts: mail server, encryption, port, login and sender, plus **Address of Caddyman**, the address links in mails point to. **Send a test mail** checks it. "Forgot password" on the login page only appears once mail is set up. Changing it needs **Settings: SMTP** and **Manage users**, since it decides where reset links go.

## Alerts

Settings → Alerts, sent by mail to every account that ticks **Mail me alerts** in its profile and has an email address:

- **A reload fails:** Caddy refused a change and Caddyman undid it. Sent right away.
- **Caddy's admin API stops answering:** after about 10 minutes, and again when it is back.
- **A certificate is about to end:** a set number of days before, checked every 6 hours, at most one mail a day per name.

An alert that names routes or addresses only goes to accounts allowed to see them.

## Only answer over HTTPS

Under Settings → General, **Only answer over HTTPS** refuses plain HTTP, also on port 5052, or redirects it to Caddyman's own route. It can only be switched on from a page opened over HTTPS, and switching it on ends every session once, so no cookie sent over plain HTTP stays valid.

Locked out by it? Start Caddyman once with `CADDYMAN_RESET_HTTPS_ONLY=true` in the `.env` file, then remove the line again.

## Behind Caddy

When Caddyman runs behind the Caddy it manages, it trusts that Caddy's `X-Forwarded-For` and `X-Forwarded-Proto`, recognised by the address of the admin API name. That decides whether the session cookie is marked secure and which address the login limit counts. For another proxy in front, set `CADDYMAN_FORWARDED_ALLOW_IPS`.
