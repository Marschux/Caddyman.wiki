With your own CA, every device that should open your sites without a warning has to trust its root certificate once. The tab **Root CA** helps hand it out. It needs the right **Root CA page**.

## Where the certificate comes from

Under [[Caddy settings]], **Root CA source** is the address where your root certificate can be downloaded, for step-ca for example `https://ca.home.example:9001/roots.pem`. Caddy's internal root is always added, since routes on "Caddy internal CA" need it too. Without a source, only Caddy's internal root is offered.

With more than one certificate, each one has its own download and check code: a device takes only the first certificate out of a file.

## The check code

A check code is the first 12 characters of the certificate's SHA-256 fingerprint. Give it to people another way, in person or on the phone. A tampered connection can swap the certificate, but not what you say out loud.

The page also shows the full SHA-256 and SHA-1 fingerprints to compare after the import; Windows calls the SHA-1 value "Thumbprint".

## Import steps

The list on the left picks a system: Windows, macOS, Debian and Ubuntu, iPhone and iPad, Android, Chrome and Edge, Firefox. Each shows the steps and, where possible, a command.

The Windows command has the certificate built in, asks for the check code and installs only if it fits. Run it in PowerShell as administrator. Do not use the import wizard with "automatically select the certificate store": Windows then puts the certificate where it does not count and says nothing.

## Without a login: `/trust`

Under Settings → General, **Offer the root CA without a login** opens `/trust` and the download to everyone who can reach Caddyman. Send people that link. The open page shows neither check code nor fingerprint on purpose: a forged copy of the page could forge those as well. The check code always comes from you.

**Point to the root CA on the login page** adds a link to `/trust` on the login page.
