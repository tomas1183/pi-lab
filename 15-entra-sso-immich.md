## Entra ID Single Sign-On for a Self-Hosted App (Immich)

### Goal
Sign in to a self-hosted photo server with a Microsoft Entra identity instead of a separate local password, using only the free tier of Entra and keeping the local password login as a fallback. It doubles as hands-on practice for the SC-300 objectives around app registrations, enterprise applications, and tokens.

---

### Architecture

- **App registration** (single tenant): defines the app to Entra. It holds the redirect URIs, the client secret, and the permissions the app may request.
- **Enterprise application**: created automatically alongside the registration. It is the tenant's local instance of the app, and it controls who may sign in. "Assignment required" is on, and exactly one user is assigned.
- **OIDC authorization code flow**: the browser is sent to Entra to sign in, then back to the app with a one-time code. The app's server exchanges that code (plus its client secret) for tokens. Only the server needs outbound internet access, so the app itself can stay reachable on the LAN and VPN only. Entra requires HTTPS redirect URIs, and the wildcard certificate from `10-reverse-proxy-fqdns.md` is what made that possible for an internal-only name.
- **App-side settings**: issuer URL (`https://login.microsoftonline.com/<tenant-id>/v2.0`), client ID, client secret, scope `openid email profile`, token endpoint auth method `client_secret_post`, signing algorithm RS256.
- **Safety choices**: auto-register is off, so only an account I link by hand can sign in. Password login stays on as a way back in if Entra or the internet is down. The client secret expires in 12 months, with a calendar reminder a month before.

---

### Setup Steps (short version)

1. Register the app (single tenant) in the Entra admin center.
2. Add the redirect URIs the app asks for (see below).
3. Create a client secret and store the value in a password manager. It is shown only once.
4. Add the `email` optional claim under Token configuration.
5. Confirm the `openid`, `profile`, and `email` Graph permissions and grant admin consent.
6. On the enterprise application, turn on assignment required and assign the user.
7. Enter the issuer URL, client ID, and secret in the app's OAuth settings.
8. Link the existing app account to the Entra identity from the app's account settings.
9. Test from a brand-new private window.

### Where redirect URIs come from
Entra does not generate them. **The app defines them**, and the app's documentation lists them. After sign-in, Entra sends the browser to a registered address, and it must match what the app asked for character for character. This blocks an attacker from redirecting the login code to their own site. The app in this project uses a web login address, a settings-page address for manual account linking, and a custom-scheme address for the mobile app.

### API permissions vs optional claims
These look similar and do different jobs.

| | What it controls | Example here |
|---|---|---|
| API permissions | What the app is **allowed to ask for** (needs consent) | `openid`, `profile`, `email`, `User.Read` |
| Token configuration (optional claims) | What is **inside the token** Entra issues | the `email` claim |

The app's documentation has no Entra section, so I had to work out which of these mattered. Entra does not always include the email in the token by default, and the app needs it, so adding the optional claim was necessary.

---

### Gotchas

**1. Login failed with a generic "authentication failed" after linking succeeded.**
The proxy log showed the sign-in at Entra worked and the app's callback then returned HTTP 400, but the app's own log did not say why. The cause was an identity mismatch. The account link had been made from a browser session already signed in to Microsoft as one account, and the login test used a different one. The app looked up the identity, did not find it, saw the email already belonged to a linked account, and refused to create a new one because auto-register was off. Private windows also share one session until every private window is closed, which hid what was happening. The Entra sign-in logs only showed one of the two sign-ins in the interactive view, because the other reused an existing session and was logged as non-interactive.
**Fix**: unlink, link again while signed in as the intended account, then test in a brand-new private window.

**2. The wrong account was assigned to the enterprise app.**
I picked the account I was signed in as instead of the one meant for daily use. Assignment-required only helps if the assigned list is right. An admin account should not be signing in to an everyday app at all, so the admin was removed from the assignment list.

**3. The mobile app failed with `AADSTS50011` (redirect URI mismatch).**
The mobile app sends a custom-scheme redirect address that this Entra app registration did not accept. The error text names the exact address that was sent, which is how I knew what was missing. The app ships a built-in forwarder: register its HTTPS address as a normal Web redirect URI, then turn on the app's "mobile redirect URI override" and enter the same address.

**4. The phone could not reach the server away from home.**
This took four checks, one layer at a time:
- **Route**: opening the server's LAN IP in a browser over the VPN worked, so the subnet route was fine.
- **DNS**: the phone was using the VPN's DNS and the lookups were reaching the DNS filter (they appeared there as loopback traffic).
- **Browser**: the real hostname loaded in Safari on cellular.
- **App**: the app still said "server not reachable." The cause was an iOS setting: **Cellular Data was turned off for that app**. With Wi-Fi off the app had no connection at all, while the browser worked.
Testing each layer on its own turned a vague failure into a one-toggle fix.

---

### Lessons Learned

- **Read the error code.** `AADSTS` codes say exactly what Entra objected to, including the value it received.
- **Check both ends.** The proxy log, the identity provider's sign-in logs, and the app's log each held part of the answer, and none had all of it.
- **Keep a fallback login.** Turning on single sign-on should not mean losing the way in when the identity provider or the internet is down.
- **The account that uses an app should not administer it.** Separate daily and admin identities, give the app an owner, and assign only the user who needs access.
- **Private windows share a session.** A "fresh" test is only fresh if every private window is closed first.
- **Isolate layers when something fails remotely.** Route, name resolution, browser, then app, tested separately, found the cause in minutes.

### Limits and Next Steps
This is a single-user lab on the free tier, so it has no Conditional Access (that needs a paid plan), and the client secret has to be rotated by hand once a year. Next steps are a Conditional Access policy during a premium trial, and putting an identity-aware proxy in front of services that have no sign-in support of their own.
