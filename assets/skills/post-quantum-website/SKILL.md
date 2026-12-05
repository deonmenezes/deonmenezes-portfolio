---
name: post-quantum-website
description: Make a website ready for post-quantum TLS - check whether it offers hybrid ML-KEM key exchange (X25519MLKEM768) and whether its certificate chain uses a P-256 CA key, then fix both on whatever serves the site (managed hosting, nginx, Apache, Caddy, HAProxy, Node.js) and prove it with a before/after check. Use when the user says "make my website post-quantum", "is my site quantum safe", "enable ML-KEM", "Chrome P-256 certificate warning", "move my certificate to a P-384 chain", or gives a domain and asks if it is ready for the Chrome change.
---

# post-quantum-website

Two fixes, in this order:
1. **Hybrid ML-KEM key exchange** (X25519MLKEM768 = X25519 + ML-KEM-768). Protects today's traffic from being recorded now
   and decrypted later by a quantum computer.
2. **A certificate whose chain has no P-256 CA key** (a P-384 or RSA chain). Chrome has announced it will stop trusting
   chains that use a P-256 CA key. P-384 is a stronger classical key; it is not post-quantum.

Post-quantum certificates themselves (Merkle Tree Certificates) are still coming. There is nothing to install for them yet.

Rules: never paste or print private keys. Back up every config file before editing it. Test the config before any
reload, and ask the user before reloading or restarting a production server. Never delete an existing certificate.

## 0. Ask only what is missing
The domain(s), and whether the user can reach the server (SSH or a shell) or only a hosting dashboard.

## 1. Confirm the current Chrome rule
Look up the latest Chrome Root Program policy and announcements for the P-256 CA key change, and tell the user the date
they give. Do not state a deadline you have not seen on a Chrome or CCADB page.

## 2. Find out who serves TLS
`curl -sI https://<domain>` and look at the headers (`server`, `cf-ray` = Cloudflare, `x-vercel-id` = Vercel,
`x-nf-request-id` = Netlify, `x-amz-cf-id` = CloudFront, `x-github-request-id` = GitHub Pages). On a server you control:
`nginx -V`, `apachectl -v`, `caddy version`, `haproxy -vv`, or the Node app's TLS code.

## 3. Check the key exchange (before)
Needs OpenSSL 3.5 or newer on the machine running the check (`openssl version`):
```bash
openssl s_client -connect <domain>:443 -servername <domain> -groups X25519MLKEM768 </dev/null 2>&1 | grep -iE "group|temp key|alert"
```
X25519MLKEM768 in the output = already on. A handshake failure = the server does not offer it.
No OpenSSL 3.5? Open the site in a current Chrome, DevTools > Security, and read the key exchange line.

## 4. Check the certificate chain (before)
```bash
openssl s_client -connect <domain>:443 -servername <domain> -showcerts </dev/null 2>/dev/null \
  | awk '/BEGIN CERT/{n++; p=1} p{print > ("cert" n ".pem")} /END CERT/{p=0}'
for f in cert*.pem; do echo "== $f"; openssl x509 -in $f -noout -subject -issuer -text | grep -E "subject=|issuer=|Public Key Algorithm|NIST CURVE|ASN1 OID|Public-Key"; done
```
cert1 is the site's own certificate; the rest are CA certificates. Also check the root named in the last issuer line.
Flag any **CA** certificate with `prime256v1` / `P-256`. A P-256 key on the site's own certificate is not what the change is about.

## 5. Fix

### Managed hosting (Cloudflare, Vercel, Netlify, GitHub Pages, CloudFront, Render, Fly...)
The provider terminates TLS, so there is no server config to edit. Report what step 3 and 4 found. If ML-KEM is missing
or a CA in the chain is P-256, find the provider's current docs or dashboard setting for post-quantum key exchange and for
choosing the certificate authority, and walk the user through it. Do not guess setting names.

### nginx (built against OpenSSL 3.5+; check `nginx -V`)
```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1:secp384r1;
```
`nginx -t`, then `systemctl reload nginx` (with the user's OK).

### Apache (mod_ssl with OpenSSL 3.5+)
```apache
SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519:prime256v1:secp384r1
```
`apachectl configtest`, then reload.

### Caddy
Caddy built with Go 1.24 or newer offers X25519MLKEM768 by default. Upgrade an older Caddy. If the Caddyfile has a
`curves` line, add `x25519mlkem768` to it or remove the line.

### HAProxy (with OpenSSL 3.5+ or AWS-LC)
```
global
    ssl-default-bind-curves X25519MLKEM768:X25519:P-256:P-384
```
`haproxy -c -f /etc/haproxy/haproxy.cfg`, then reload.

### Node.js (only if `node -p process.versions.openssl` is 3.5 or newer)
```js
https.createServer({ key, cert, ecdhCurve: 'X25519MLKEM768:X25519:P-256:P-384' }, app)
```

### The certificate
If step 4 found a P-256 CA key, get a new certificate from a chain without one:
- **Let's Encrypt:** check its current chains on letsencrypt.org/certificates. Its ECDSA intermediates and roots are P-384.
  With certbot: `certbot certonly --cert-name <name> --key-type ecdsa --elliptic-curve secp384r1 --force-renewal -d <domain>`
  (keep the same plugin/webroot options the existing certificate uses: see `/etc/letsencrypt/renewal/<name>.conf`).
- **A paid CA:** ask for their P-384 (or RSA) chain and install the full chain they give you.
- **Managed hosting:** pick a CA or certificate type in the dashboard whose chain is not P-256 (see above).
Point the server at the new full chain, test the config, reload with the user's OK.

## 6. Prove it (after)
Run steps 3 and 4 again. Answer with a short table:

| check | before | after |
| --- | --- | --- |
| hybrid ML-KEM (X25519MLKEM768) | | |
| CA keys in the chain | | |
| certificate expires | | |

Then one line on anything left for the user to do (a dashboard setting, a reload they still have to approve).
