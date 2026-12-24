# SubZeroDev Licensing authority — licensor guide

This repository holds the deployment definition of one release of the SubZeroDev Licensing
authority, and the documentation for running it yourself. Each release is a tag, `vN`. The
definition at that tag names the exact images it was tested with, pinned by digest.

Everything a release is made of is public: the images, this definition, the operator client and
the client packages. Obtaining them needs no account and no sign-in. What a release will not do
without a server license is serve: once, at first install, you enroll it with the purchase key
you bought from SubZeroDev (see [Server license](#server-license)). After that it needs nothing
from SubZeroDev.

## What you must provide

- **A Linux host** with Docker Engine and the Docker Compose v2 plugin (`docker compose`).
- **A POSIX shell** (`sh`) with its standard utilities (`printf`, `tr`, `cut`).
- **OpenSSL 3** (`openssl`), to generate the secrets.
- **git**, to fetch the deployment definition.
- **The .NET SDK 10**, to install and run the operator client.
- **A purchase key** for the SubZeroDev Licensing server, which you enter once to enroll.
- **Outbound HTTPS from the host** while you enroll, and only then.
- **A DNS name** for the authority, which your client applications will reach it at.
- **A TLS certificate and key for that name**, issued by a certificate authority your client
  applications' machines trust: the full chain as `fullchain.pem` and the private key as
  `privkey.pem`, both PEM.

## First install

Run these on the host, in this order, in one shell session. Replace the values in angle
brackets with your own. First set the release you are installing:

```sh
export LICENSING_VERSION='<the release, such as 2.0.1>'
```

1. Fetch the deployment definition for the release, and work inside it from here on:

   ```sh
   git clone --depth 1 --branch "v$LICENSING_VERSION" https://github.com/AbsoluteZeroDev/SubZeroDev.Licensing.Server.git licensing-authority
   cd licensing-authority
   ```

2. Generate the three secrets with the commands under
   [Generating and installing the three secrets](#generating-and-installing-the-three-secrets).
3. Supply them and your TLS certificate: the commands of step 2 write `.env` beside
   `compose.yaml`; copy `fullchain.pem` and `privkey.pem` into a directory named `tls` beside it.
4. Enroll the host with your purchase key. It asks for the key without echoing it, and exits
   `0` once the server license is saved:

   ```sh
   docker compose run --rm enroll
   ```

   This is the only step that reaches SubZeroDev. Any other exit code is under
   [Enrolling](#enrolling); none of them changes anything, so correct the cause and run it again.
5. Start the definition:

   ```sh
   docker compose up --detach
   ```

6. Install the operator client from nuget.org:

   ```sh
   dotnet tool install --global SubZeroDev.Licensing.Operator --version "$LICENSING_VERSION"
   export PATH="$PATH:$HOME/.dotnet/tools"
   ```

7. Check the host with the operator client's health command:

   ```sh
   export LICENSING_AUTHORITY_ADDRESS='https://<your DNS name>'
   subzerodev-licensing health
   ```

   It prints `{"revision":...}` and exits `0` once the host serves. If `LICENSING_HTTPS_PORT` is
   not `443`, add `:<that port>` to the address. If the host does not start, its log names the
   reason: see [When the host refuses to start](#when-the-host-refuses-to-start).

## Generating and installing the three secrets

The host needs three secrets:

- **the signing key**, which signs every activation evidence the authority issues;
- **the operator credential**, which the operator client presents, and its SHA-256 digest,
  which is all the host keeps;
- **the store password** of the bundled PostgreSQL store, or the connection string of an
  existing store.

Run these in the definition's directory. They write the signing key, its verification key, the
operator credential, and the configuration file `.env` that the definition reads:

<!-- command: generate-secrets -->
```sh
umask 077
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out signing-key.pem
openssl pkey -in signing-key.pem -pubout -out verification-key.pem
operator_credential=$(openssl rand -base64 32 | tr '+/' '-_' | tr -d '=\n')
printf '%s\n' "$operator_credential" > operator-credential.txt
{
  printf 'LICENSING_SIGNING_KEY_PEM_B64=%s\n' "$(openssl base64 -A -in signing-key.pem)"
  printf 'LICENSING_OPERATOR_CREDENTIAL_SHA256=%s\n' "$(printf '%s' "$operator_credential" | openssl dgst -sha256 -r | cut -c1-64)"
  printf 'LICENSING_DB_PASSWORD=%s\n' "$(openssl rand -hex 24)"
} > .env
```

What each file is for:

| File | Holds | Keep it |
|---|---|---|
| `.env` | The three values the definition reads at every start | On the host, readable only by you. Anyone who can read it can sign evidence. |
| `signing-key.pem` | The signing key | Off the host, in your backup. The host reads it from `.env`. |
| `verification-key.pem` | The signing key's public half | Anywhere. Every client application is configured with it. |
| `operator-credential.txt` | The operator credential | Off the host, where your operators can reach it. |

Once `.env` is written, copy `signing-key.pem` and `operator-credential.txt` to your backup and
to your operators, and `verification-key.pem` to where you build your applications. Then remove
the two secret files from the host:

```sh
rm signing-key.pem operator-credential.txt
```

**Using an existing PostgreSQL store** instead of the bundled one: replace the
`LICENSING_DB_PASSWORD` line of `.env` with
`LICENSING_DATABASE_CONNECTION_STRING=<its connection string>`, and start the definition with
`docker compose -f compose.yaml -f compose.external-store.yaml up --detach`. The host creates its
schema in an empty store the first time it starts.

`.env` also takes two optional values: `LICENSING_TLS_DIR`, the directory holding
`fullchain.pem` and `privkey.pem` (default `./tls`), and `LICENSING_HTTPS_PORT`, the one port the
definition publishes (default `443`).

Installing them is the definition's own work. At every start a one-shot step writes the three
secrets from `.env` as files readable only by the host's account, in a volume the host mounts
read-only. There is no other way to give the host its secrets.

## Server license

The host serves only with a server license: evidence, signed by SubZeroDev, that a purchase key
activated the server product for this host's signing key. Enrolling obtains it and saves it in
the definition's `server-license` volume. At every start the host checks it against the
SubZeroDev key built into the release, offline; the host never contacts SubZeroDev to start or
to serve.

The server license belongs to the signing key, not to the machine. A restore or a move to a new
machine with the same signing key and the same saved evidence starts without enrolling again.
A new signing key needs a new enrollment.

### Enrolling

`docker compose run --rm enroll` reads the purchase key from the terminal without echoing it,
or from standard input when one is piped. The key is never stored. The release already holds
the address and the public client credential it enrolls against. Every exit other than `0`
leaves the saved server license as it was.

| Exit code | Name | Means | Do |
|---|---|---|---|
| `0` | `Success` | The server license was obtained, checked and saved. | Start or restart the host. |
| `2` | `Usage` | An argument was given, or the definition's enrollment values were changed. | Run `docker compose run --rm enroll` from the release's definition, unmodified. |
| `3` | `PurchaseKeyUnavailable` | No purchase key was entered. | Run it at a terminal, or pipe the key on standard input. |
| `4` | `SigningKeyUnavailable` | The signing key in `.env` could not be read or used. | Correct `LICENSING_SIGNING_KEY_PEM_B64` in `.env`. |
| `5` | `Refused` | SubZeroDev refused the key; the reason is on standard error. | Check the purchase key. `ActivationLimitReached` means its allowance is used: contact SubZeroDev. `AuthenticationRefused`, `InvalidRequest` or `IncompatibleAuthority` means the release is too old: upgrade. |
| `6` | `AuthorityUnavailable` | SubZeroDev's authority could not be reached or could not answer. | Check outbound HTTPS from the host, then try again later. |
| `7` | `EvidenceRejected` | What came back is not a server license for this host; the reason is on standard error. | Nothing was saved. Check that nothing between the host and SubZeroDev answers in its place. |
| `8` | `SaveFailed` | The server license could not be written to the volume. | Fix the volume and run it again; a re-run uses nothing more of the allowance. |

### When the host refuses to start

Without a valid server license the host exits before it opens the store, and its log names one
of the reasons below. Read it from the container, because `docker compose logs` can show nothing
for it:

```sh
docker logs "$(docker compose ps -aq authority-host)"
```

The host restarts until the cause is fixed, so the reason repeats.

| Reason | Means | Do |
|---|---|---|
| `ServerLicenseAbsent` | Nothing has been enrolled. | Enroll. |
| `ServerLicenseUnreadable` | The saved server license cannot be read, or is too large. | Fix the `server-license` volume's permissions, or restore it from your backup. |
| `ServerLicenseCorrupt` | The saved server license is damaged or altered. | Restore it from your backup, or enroll again. |
| `ServerLicenseWrongIssuer` | It was not signed by SubZeroDev. | Enroll with your purchase key. |
| `ServerLicenseWrongProduct` | It is a license for some other product, not the server. | Replace it: restore your own backup, or enroll. |
| `ServerLicenseWrongIdentity` | It was issued for another signing key: the key changed since enrolling, or the server license was copied from another server. | Restore the signing key it was issued for, or enroll the new key. |

## Licensing terms

- **The release is free to obtain.** The images, this definition, the operator client and the
  client packages are public, and anyone may download them.
- **Serving needs a server license.** A host serves only after you enroll it with a purchase key
  for the SubZeroDev Licensing server, bought from SubZeroDev. A copy you are given serves no
  sooner than one you download.
- **A purchase key enrolls a set number of signing keys.** A purchase key enrolls two: one for
  production and one for staging or test. Enrolling the same signing key again uses nothing
  more of it.
- **An enrolled host never needs SubZeroDev again.** It starts and serves offline, with no
  renewal and no check-in. Upgrading to a later release needs no new enrollment.
- **The server license covers your host, not your applications.** Your applications use the
  client packages and are licensed by your authority, not by SubZeroDev.
- **The purchase terms**, including price and the allowance, are those you accept when you buy
  the purchase key. They are published in [terms/server-purchase-terms.md](terms/server-purchase-terms.md).
- **The client packages' license** is in [terms/sdk-license-terms.md](terms/sdk-license-terms.md)
  and is packed into every package. It lets you ship the packages in your applications at no
  per-copy charge, with a licensed SubZeroDev authority.

## Operator client commands

The operator client is the .NET tool `subzerodev-licensing`. It reads the authority's address
from `--authority <https address>` on any command, else from `LICENSING_AUTHORITY_ADDRESS`, else
from the address `setup` saved. At a terminal with none of the three, the first command asks for
the address, shows a suggested one and saves the answer; nothing is contacted until you accept
an address. The credential comes from `LICENSING_OPERATOR_CREDENTIAL`.
When that variable is unset and the tool runs at a terminal, it asks for the credential without
echoing it. The credential is never an option. With the variable set, the tool uses it only for
an address you named with `--authority` or `LICENSING_AUTHORITY_ADDRESS`, never for a saved one.
Once sign-in is set up (see [Signing in with your OpenID server](#signing-in-with-your-openid-server)),
`subzerodev-licensing login` signs you in once in a browser, and later commands use that sign-in
instead of the credential.

```sh
export LICENSING_AUTHORITY_ADDRESS='https://<your DNS name>'
export LICENSING_OPERATOR_CREDENTIAL="$(cat '<your copy of operator-credential.txt>')"
```

Each command prints one JSON object on standard output and exits `0`, or prints one line on
standard error and exits with a code from the table below.

| Command | Does | Prints |
|---|---|---|
| `subzerodev-licensing setup` | Asks for the authority address, showing a suggestion, and saves it. With `--authority <https address>` it saves that without asking. Contacts nothing. | `authority` |
| `subzerodev-licensing login` | Opens your browser at the authority, where you sign in at your OpenID server. The tool waits on `127.0.0.1` for the answer, saves the sign-in for that authority address and never prints it. Fails with `Refused` (`sign_in_not_configured`) if sign-in is not set up. | `displayName`, `expiresAt` |
| `subzerodev-licensing logout` | Ends the saved sign-in at the authority and deletes it from this computer, even when the authority cannot be reached. | `signedOut`, `serverEnded` |
| `subzerodev-licensing products list` | Lists every product with its own default allowance and the one in force. | `serverDefaultAllowance` and `products`, each with `productId`, `displayName`, `defaultAllowance` (`null` when it has none) and `effectiveDefaultAllowance` |
| `subzerodev-licensing products create --name <display name>` | Adds a product. The server makes its id; you never type one. A name already in use is refused (`product_name_taken`). | `productId`, `displayName` and the product's `clientCredential` |
| `subzerodev-licensing products create --product <product id> --name <display name>` | Creates a product with an id you choose (the form of earlier releases). A product id is 1–64 characters of lowercase letters and digits, separated by single `.` or `-`. | `outcome` (`created`, `credentialReissued` or `alreadyInState`) and, unless `alreadyInState`, the product's `clientCredential` |
| `subzerodev-licensing products set-default [--product <product id>] --allowance <count>` | Sets the product's default allowance. Use `--clear` in place of `--allowance <count>` to fall back to the server's. At a terminal without `--product` it lists the products to choose from. | the product, as in `products list` |
| `subzerodev-licensing settings set-default --allowance <count>` | Sets the server's default allowance, which a product without its own uses. | `defaultAllowance` |
| `subzerodev-licensing products rotate-credential --product <product id>` | Replaces the product's client credential. The old one stops working at once. | `clientCredential` |
| `subzerodev-licensing licenses issue [--product <product id>] [--allowance <count>] [--customer <email>] [--notify]` | Issues a license. The allowance is `--allowance`, else the product's default, else the server's. Without `--product`, at a terminal, it lists the products and can add one by name; a product added on the way prints its credential first, even if issuing then fails. Without a terminal, a missing product exits `2`. With both options and no customer it is the command of earlier releases. `--customer` records the customer's email address on the license; `--notify` also emails the key to it (see [Customers, new keys and email](#customers-new-keys-and-email)). | `licenseId`, `licenseKey`, `issuedAt`; with a product id or default allowance also `productId` and `allowance`; with `--customer` also `customerEmail`; with `--notify` also `delivery` |
| `subzerodev-licensing licenses disable --license <license id>` | Disables a license. It can no longer create an activation. | `outcome` (`applied` or `alreadyInState`) |
| `subzerodev-licensing licenses count --license <license id>` | Reports a license's active activations. | `activeActivationCount` |
| `subzerodev-licensing licenses show --license <license id>` | Shows a license and every activation it has, active or revoked. It never shows the license key, a credential or a machine fingerprint. | `licenseId`, `productId`, `allowance`, `status`, `issuedAt` and `activations`, each with `activationId`, `status`, `createdAt` and `revokedAt` (`null` while active), oldest first |
| `subzerodev-licensing licenses resend --license <license id> [--customer <email>] [--end-old-key]` | Makes a new key for a license, emails it to the customer and prints it. The license, its allowance and its machines are unchanged. The old key keeps working for 24 hours unless you give `--end-old-key`, which ends it at once. `--customer` records or replaces the address first; without one the license must already have an address. Asks to confirm at a terminal. | `licenseId`, `licenseKey`, `replacedAt`, `oldKeysValidUntil`, `customerEmail`, `delivery`, `earlierEmailMayArrive` |
| `subzerodev-licensing licenses find --customer <email>` | Lists the licenses recorded for a customer's address. | `licenses`, each with `licenseId`, `productId`, `allowance`, `status` and `issuedAt` |
| `subzerodev-licensing licenses set-customer --license <license id> --customer <email>` | Records or changes a license's customer address. Use `--clear` in place of `--customer <email>` to remove it. | `licenseId`, `customerEmail` (`null` once removed) |
| `subzerodev-licensing activations revoke --activation <activation id>` | Revokes one activation, freeing its seat. | `outcome` (`applied` or `alreadyInState`) |
| `subzerodev-licensing health` | Checks the host is serving. Needs no credential. | `revision` |

`products create` (both forms) and `products rotate-credential` print a client credential exactly once. Keep
it: the host stores only its digest. Run `products rotate-credential` if it is lost.

| Exit code | Name | Means | Do |
|---|---|---|---|
| `0` | `Success` | The host did it. | Use the output. |
| `2` | `Usage` | An unknown command, a missing or malformed argument, no `https` authority address, a missing product with no terminal to choose one, or the credential variable set with only a saved address. | Correct the command. |
| `3` | `CredentialUnavailable` | No credential in the environment, no valid saved sign-in and no terminal to ask on, or a `login` the browser never completed within five minutes. | Set `LICENSING_OPERATOR_CREDENTIAL`, run `login`, or run at a terminal. |
| `4` | `AuthorityUnreachable` | No answer: the name did not resolve, the connection or TLS failed, a redirect, or nothing within 30 seconds. | Check the address, the proxy and the certificate. Before re-running `licenses issue`, accept that a second license may result. |
| `5` | `AuthenticationRefused` | The host refused the credential or the saved sign-in. | Check the credential against the digest in `.env`, or run `login` again. |
| `6` | `HostTooOld` | The host predates this operator client. | Upgrade the host to the operator client's release. |
| `7` | `Refused` | The host refused the input; the reason is on standard error. | Correct the input. |
| `8` | `StorageFailure` | The host could not reach its store. | Try again later. |
| `9` | `UnexpectedResponse` | Any other answer. | Read the host's log. |
| `10` | `DeliveryFailed` | The key was made and is printed, but the mail service refused the email, did not answer, or could not be asked (`delivery` is `failed`, `unknown` or `notPossible`). | Give the customer the key yourself, or check the mail settings. |

### Customers, new keys and email

A license can carry its customer's email address, and the authority can email a key to it. Both
are optional: without mail set up, every command above works as before.

- **Set up mail on the settings page** (`<your authority address>/settings`, the **Email**
  section, with the operator credential). Choose **Resend**, which needs only its API key as the
  password and fills in its own host, port and user, or any other SMTP server, which needs a host and a port. Mail goes only over TLS:
  implicit TLS on port 465, or STARTTLS, which is required, on any other port. Add the address the mail is sent from, and a
  support address that is shown to customers. **Send test email** sends one to an address you give.
- **The mail password is stored encrypted**, with a key derived from the signing key file, and
  is bound to the host, port and user it was saved with. Change any of the three and the authority
  refuses the save (`secret_required`) until you enter the password again. The password is never
  shown again, and an SMTP server whose certificate does not match its host receives no password.
- **`licenses issue --customer <email> --notify`** issues a license and emails its key. **`licenses
  resend`** makes a new key for a lost or leaked one and emails it. The operator always receives
  the key in the output, whether or not the email arrives.
- **`delivery`** says what the mail service did: `sent` (it accepted the email), `failed` (it
  refused it), `unknown` (it did not say, so the email may still arrive), `notPossible` (mail is
  not set up, or the license has no address) or `notRequested`. The tool exits `10` for the last
  three failures after printing the key.
- **The old key works for 24 hours** after a replacement, so a customer is not locked out while
  the email is on its way. `--end-old-key` ends it at once; it always succeeds, even with no mail
  set up. Without `--end-old-key`, a replacement that cannot be emailed is refused and changes
  nothing. A second replacement within one minute is refused (`key_recently_replaced`).
- **A license has one limit.** Activations made with the old key and the new one count together.
- **No log and no stored value holds a license key, a customer's email address or the mail
  password.** The authority stores a hash of each key, so a key cannot be read back; keep your
  copy of the output.
- **Losing the signing key file loses the mail password too.** Enter it again on the page.

### A customer lost a machine

A lost or wiped machine keeps its seat until you revoke it. To free the seat:

1. Find the customer's license id. It was printed when you issued the license.
2. Run `subzerodev-licensing licenses show --license <license id>`. Every activation of the
   license is listed oldest first, with the time it was made. When `status` is `active` for as
   many activations as the `allowance`, the license is full.
3. Choose the activation to free. The listing never names a machine, so find it by
   elimination: the activation ids of the customer's working machines are the ones the
   application reports, and the one left over is the lost machine's. Where the application does
   not show its id, go by when each was made. Revoking the wrong one frees a seat on a machine
   that is still in use; evidence already issued keeps working, and that machine activates
   again when it next needs to.
4. Run `subzerodev-licensing activations revoke --activation <activation id>`. The output is
   `applied`.
5. Ask the customer to activate on the new machine. Run `licenses show` again to see the
   revoked activation and the new one.

`licenses show` needs a host of the release that added it. A host of release `2.0.2` or earlier
makes it exit `6` (`HostTooOld`); every other command still works there. Upgrade the host, as
described under [Upgrading](#upgrading).

## Signing in with your OpenID server

Sign-in is optional. Without it, the operator credential works as before, and applications
activate whether or not it is set up and whether or not your OpenID server is up. Nothing in this
section is needed to run the authority.

To set it up, open `<your authority address>/settings` in a browser. The page asks for the
operator credential, which stays in that browser tab and is never stored. Any OpenID Connect
server that supports the authorization-code flow with PKCE will do.

1. Register a client at your OpenID server, with `<your authority address>/sign-in/callback` as its
   return address.
2. On the page, enter the server's issuer address, the client id, the authority's own public
   address and, if the client has one, its client secret. Add the people who may sign in by the
   permanent identifier (`sub`) your server gives them, not by email address.
3. Save. The authority reads the server's discovery document first. An unreachable server, or one
   that offers only `private_key_jwt` for clients, refuses the save and leaves the old settings in
   use.
4. Choose **Test sign-in** and sign in in the browser it opens. The page then shows the identifier
   your server returned and whether that person is on the list. A test creates no session. Sign-in
   stays off until a test has completed with the saved settings.

Things to know:

- **Only the operator credential changes these settings.** A sign-in cannot. The same holds for the
  products' mail settings: a signed-in person gets `operator_credential_required`.
- **Editing only the people does not contact your OpenID server.** The secret, its method and the
  completed test stay.
- **A secret belongs to one destination.** Changing the issuer, the client id, the public address or
  the token endpoint your server names stops the stored secret being sent anywhere. Enter it again
  and run a new test.
- **The client secret is stored encrypted**, with a key derived from the signing key file. It is
  never shown again, and no answer or log holds it.
- **The reverse proxy logs no query string of a `/sign-in/` request**, because it can hold a
  one-time code. The definition's proxy already does this; keep it if you run your own.
- **Losing the signing key file also loses the stored client secret,** and later the mail password.
  Enter them again after installing a new key.

### Signing in and out from the tool

Once a test has completed, `subzerodev-licensing login` signs a person on the list in. Any command
run at a terminal with no credential in the environment and no valid saved sign-in does the same
first.

- **`login` opens the browser** at your authority, which asks whether to sign in the licensing tool on
  this computer before it goes to your OpenID server. The answer returns to
  `http://127.0.0.1:<port>/callback` on this computer and nowhere else, with a one-time code that
  works once, for 60 seconds, and only for the tool that began the sign-in.
- **A person not on the list gets a page saying so** and no session. Add them on the settings page.
- **A sign-in lasts 10 hours, or 2 hours without use,** whichever comes first. It ends at once on
  `logout`, and when the person is removed from the list, or the issuer or client id changes.
- **The saved sign-in is for one address.** On Windows it is encrypted for the current user; elsewhere
  only that user can read the file. It is never printed and never sent to another address, and a
  credential in the environment is never used together with it.
- **With your OpenID server down,** existing sign-ins, the operator credential and activation keep
  working; only a new `login` waits.

### Signing in at the web console

Open `<your authority address>/console` in a browser and choose **Sign in**. You go to your OpenID
server and come back to the console, signed in by a cookie only that address sees. The console shows
the products with their default allowances, sets a product's or the server's default, finds licenses
by a customer's email address or by id, and shows a license with its activations. It also does what
the tool does to a license: **issue** one (for a product, with an allowance and a customer address if
you like, and with the key emailed if you ask), **replace the key** (with or without ending the old
keys at once), **set, change or clear the customer's address**, **disable** a license and **revoke** an
activation. Under **Products** it also **adds a product** and **rotates** a product's client
credential. Rotating asks first, because the old credential stops working at once. A new credential is
shown once, as a key is, and is gone when you leave the view.

The console has three tabs: **Licenses** (issue and find), **Products** (products and both kinds of
default) and **Settings**. **Licenses** lists every license, newest first, 50 at a time, with the
customer, product, machines used of the allowance, status and issue date. Narrow it by product, by
status, and with the box at the top by part of a customer's address (Ctrl+K puts the cursor there). A
license without an address is listed too. Selecting a row opens it, and a license id can still be
entered by hand. A license opens in its own view with a button back. Buttons show a
symbol; rest the pointer on one to read what it does. The buttons at the top right change the text size
(three steps) and switch between light and dark. Until you choose, the theme follows your system. The
browser keeps those two choices and nothing else, and the settings page follows them.

#### The web console's header

Both settings are optional environment values of the `authority-host` service:

| Value | What it is | Unset |
| --- | --- | --- |
| `LICENSING_CONSOLE_TITLE` | The page's title, 1 to 60 characters | *Licensing* |
| `LICENSING_CONSOLE_LINKS` | Up to 6 `label=https-address` pairs separated by `;`, shown as a row of related sites | No row |

The host refuses to start, with `ConsoleSettingsInvalid`, on a value outside these forms.

- **A person not on the list gets a page saying so** and no cookie. Add them on the settings page.
- **With sign-in unset the console says so** and offers nothing. The operator credential never signs in
  there and the console never asks for it; settings still need the credential at `/settings`.
- **A sign-in lasts 10 hours, or 2 hours without use,** as with the tool, and ends at once on **Sign out**
  and when the person is removed or the issuer or client id changes.
- **A key is shown once, on the page, beside what happened to its email,** and nowhere else: it is in
  no address, no browser storage and no log, and it is gone when you reload, leave, sign out, or do
  the next thing. If the email failed or its outcome is unknown, the page says so in words; give the
  customer the key yourself, or replace it. Replacing a key with the old ones still working may leave
  an earlier email carrying an old key in the customer's inbox, and the page says when that can happen.
- **Disabling a license and revoking an activation each ask first,** naming what they act on, and say
  what happened, including that it was already so. A button sends its request once and does nothing
  more until the answer comes.
- **The cookie reaches the version 4 and 5 operator routes only,** with the headers the console's own page
  sends. It is refused on the client routes, on versions 1 to 3, on the settings routes and on
  `/settings`.
- **Serve the console over HTTPS only,** as you do the rest: the cookie is `Secure`, so a browser at
  an `http://` address never keeps it.

## Configuring a client application

A client application uses the `SubZeroDev.Licensing.Client` package from nuget.org, and is
configured with three values:

- **the authority address**, `https://<your DNS name>`;
- **the product's client credential**, as `products create` or `products rotate-credential`
  printed it;
- **the verification key**, the contents of `verification-key.pem`.

```csharp
var creation = LicensingClient.Create(new LicensingClientOptions(
    new Uri("https://licensing.example.com"),
    clientCredential,
    verificationKeyPem));
```

`creation.Client` is the configured client when `creation.Succeeded`; otherwise
`creation.Failure` names the value that was wrong. The verification key is built into each
release of your application; the application verifies evidence offline with it.

The application activates a machine once, keeps the evidence it receives, and verifies that
evidence offline from then on:

```csharp
var client = creation.Client!;
ProductId.TryCreate("com.example.app", out var product);

// Identify the machine. On Windows, the SubZeroDev.Licensing.MachineIdentity.Windows package
// does this: new WindowsMachineIdentityProvider().GetCandidates().Candidates
MachineFingerprint.TryCreate("example-scheme", 1, machineValue, out var fingerprint);
MachineFingerprintCandidates.TryCreate([fingerprint!], out var machine);

// Once per machine, online: exchange the license key for evidence and keep it.
var activation = await client.ActivateAsync(product!, licenseKey, machine!);
if (activation.Succeeded) File.WriteAllText(evidencePath, activation.Evidence);

// On every start, offline. When IsLicensed is false, Failure says why.
var evidence = File.Exists(evidencePath) ? File.ReadAllText(evidencePath) : null;
var verification = client.Verify(evidence, product!, machine!);
```

`LicensingClient` is in the `SubZeroDev.Licensing.Client` namespace and the other types are in
`SubZeroDev.Licensing`. `ActivateAsync` returns `activation.Failure` when it refuses, such
as `ActivationLimitReached`.

## Your responsibilities

The host does not do these for you. They are yours:

- **TLS certificates.** Obtaining the certificate for your DNS name, renewing it before it
  expires, and replacing `fullchain.pem` and `privkey.pem` (then `docker compose restart proxy`).
- **Host security.** The host machine, its Docker daemon, who can sign in to it, and the `.env`
  file that holds the secret values. Anyone who can read `.env` holds your signing key and your
  operator credential's digest.
- **Backups of the store and the signing key.** The host neither takes nor checks backups. Back
  up the store and the server license with the commands under
  [Backup and restore](#backup-and-restore), and keep `signing-key.pem` in your backup. Without
  them, a lost host loses every product, license and activation, the ability to sign, and its
  server license.

## The signing key

- **There is no rotation.** The authority signs with one key for as long as you run it.
- **A lost key means no new evidence can be issued.** Without it the authority cannot sign.
- **A lost key also loses the stored secrets.** The OpenID client secret (and, later, the mail
  password) are encrypted with a key derived from it, and must be entered again.
- **A leaked key lets someone else sign evidence that verifies.** Your applications cannot tell
  their evidence from yours.
- **Recovery takes a new key, plus application releases configured with its verification key.**
  Generate a new key, install it, and ship releases of every application configured with the new
  verification key. Releases configured with the old one cannot verify evidence signed by the
  new key.
- **Evidence signed under a lost but unleaked key keeps verifying.** Applications already
  configured with its verification key go on accepting the evidence they hold.

## Backup and restore

Back up three things together: the store, the signing key and the server license. Restored
together, they start a host with no enrollment and no outbound access. Restored with a different
signing key, the server license does not match it, and the host refuses to start until you
enroll that key.

These commands work on the bundled store; run them in the definition's directory. With an
existing store of your own, back the store up with your own PostgreSQL tooling, and run only the
lines that name `server-license`.

Back up the store to `licensing-store.sql` and the server license to `server-license`:

<!-- command: backup -->
```sh
umask 077
docker compose exec -T db pg_dump --username licensing --dbname licensing > licensing-store.sql
docker compose run --rm --no-deps -T --entrypoint cat authority-host /run/server-license/evidence > server-license
```

The backup holds every product, license and activation, and the digests of the client
credentials, so the first command makes it readable only by you. It does not hold the signing
key or `.env`; back those up separately.

Restore `licensing-store.sql` and `server-license` into an empty store. The first command
**deletes the current store and server license**. The restore is all or nothing; if any command
fails, start again from the first:

<!-- command: restore -->
```sh
docker compose down --volumes
docker compose up --detach --wait db
docker compose exec -T db psql --username licensing --dbname licensing --set ON_ERROR_STOP=1 --single-transaction --quiet < licensing-store.sql
docker compose run --rm --no-deps -T --entrypoint cp enroll /dev/stdin /run/server-license/evidence < server-license
docker compose up --detach
```

## Upgrading

Upgrading takes six steps, run in the definition's directory, and no new enrollment: the
saved server license goes on licensing the new release. First set the release you are
upgrading to:

```sh
export LICENSING_VERSION='<the new release>'
```

1. Fetch the definition for the new release:

   ```sh
   git fetch --depth 1 origin tag "v$LICENSING_VERSION"
   git checkout "v$LICENSING_VERSION"
   ```

2. Pull its images, while the old release is still serving:

   ```sh
   docker compose pull
   ```

3. **Stop the proxy and the host**, so nothing changes the store while you back it up:

   ```sh
   docker compose stop proxy authority-host
   ```

4. **Back up the store** with the backup command above. This step is required. The host cannot
   see whether you took a backup, so nothing stops an upgrade without one, and without one there
   is no way back.
5. Start the new release:

   ```sh
   docker compose up --detach
   ```

   The new host brings the store forward to its release as it starts, all or nothing.
6. Update the operator client from nuget.org:

   ```sh
   dotnet tool update --global SubZeroDev.Licensing.Operator --version "$LICENSING_VERSION"
   ```

**There is no downgrade.** If the new host fails to start, the store is unchanged: check out the
previous release's tag and run `docker compose up --detach` again. After a successful upgrade the
previous release refuses the upgraded store, so going back means restoring the backup from step 4
with the previous release's definition: check out its tag, then run the restore commands.
