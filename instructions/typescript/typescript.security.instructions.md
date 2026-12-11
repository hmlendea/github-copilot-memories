---
description: "Use for TypeScript security, sensitive data, personal data, masking, logs, exception messages, telemetry, secrets, or configuration values."
applyTo: '**/*.{ts,tsx,cts,mts}'
---
## TypeScript

### Security
- Never disclose sensitive data in logs, exception messages, or telemetry without masking it. This includes PAN/card numbers, CVV, passwords, keys, tokens, connection strings, and personal data, including names, e-mail addresses, phone numbers, postal addresses, IP addresses, and account identifiers.
- Never hardcode secrets, connection strings, or machine-specific paths in source code or tracked configuration files (`.env`, `environment*.ts`, `config/*.json`, `package.json`). Read them at runtime from environment variables (`process.env`) or a secret store; retain placeholders only in tracked files.

### Security Rules

One directive per TypeScript security rule. Thresholds reflect the strictest values.

#### Secrets, Credentials And Authentication
- Regenerate the session upon user authentication (`req.session.regenerate()`) to prevent session fixation.
- Never hardcode passwords in values assigned to names or properties containing `password`, `pwd`, `passwd`, or `passphrase`; read credentials from configuration or a secret store at runtime.
- Never hardcode secrets in values assigned to names containing `api[_.-]?key`, `auth`, `credential`, `secret`, or `token` (randomness sensitivity 5.0); read them from configuration or a secret store at runtime.
- Never hardcode credentials passed to authentication APIs (database clients, `jsonwebtoken` secrets, session secrets); load them from environment variables or a secret store.
- Never hardcode cryptocurrency wallet mnemonic phrases; load them from a secret store at runtime.
- Never create session cookies from user-controlled input; generate session identifiers on the server.
- Never log confidential information; configure logging libraries to redact secrets (the `secrets` option of `signale`).

#### Injection And User-Controlled Input
- Configure XML parsers to prohibit external entities; never set `noent: true` in libxmljs (`parseXmlString` is secure by default).
- Never execute code dynamically with `eval()`, `new Function()`, or string arguments to `setTimeout()` and `setInterval()`.
- Never construct templates dynamically from user-controlled input; compile only static templates and pass data as context.
- Never construct OS commands from user-controlled input; pass a fixed command with an argument array to `child_process.execFile()` or `spawn()` without a shell.
- Never let user-controlled input inject options into OS command arguments; validate the values and separate options with `--`.
- Never construct database queries from user-controlled input; use parameterised queries or prepared statements.
- Never pass user-controlled input to NoSQL queries without validating its type (exclude objects containing operators, for example `$where` and `$ne`); sanitise it with a schema.
- Never execute dynamically constructed code from user-controlled input (`eval()`, `Function()`, `vm.runInContext()`).
- Never construct system command arguments from user input without strict validation with a list of permitted values.
- Never format SQL queries with string concatenation or template literals; use parameterised queries with bound parameters.

#### Denial Of Service And Resource Consumption
- Never construct regular expressions from user-controlled input without escaping it (`escape-string-regexp`) prior to `RegExp()`.
- Never apply regular expressions vulnerable to catastrophic backtracking (nested or overlapping quantifiers, for example `(a+)+`) to user-controlled input.
- Limit the total uncompressed size, the number of files, and the compression ratio when expanding archives.
- Limit request content length to 2,000,000 bytes for standard requests and 8,000,000 bytes for file uploads (`express.json({ limit })`, `multer` `limits.fileSize`).

#### Files, Archives And Processes
- Never set loose POSIX permissions (`fs.chmod()` with `0o777` or `0o666`); grant other users no access, and set `process.umask()` restrictively.
- Never store files in publicly writable directories (`/tmp`, `/var/tmp`, `os.tmpdir()`); use a dedicated directory with restricted permissions.
- Invoke OS commands by absolute path, never by searching `PATH`.
- Never construct file paths from user-controlled input; resolve the path and verify it remains within the intended base directory.
- Verify that the resolved path of each archive member remains within the destination directory prior to extraction, to prevent zip slip.
- Restrict file uploads: store them via `multer` `diskStorage` in a dedicated `destination`, with random filenames and size and type limits.
- Never execute OS commands via a shell (`child_process.exec()`, `shell: true`); use `execFile()` or `spawn()` without a shell.

#### Cryptography And Randomness
- Use robust ciphers (AES); never DES, 3DES, RC2, RC4, or Blowfish.
- Never use `Math.random()` for security-sensitive values; use `crypto.randomBytes()`, `crypto.randomUUID()`, or `crypto.getRandomValues()`.
- Use RSA and DSA keys of at least 2048 bits and elliptic curves of at least 224 bits.
- Never use weak hash algorithms (MD2, MD4, MD5, MD6, HAVAL-128, RIPEMD, SHA-1) for security purposes; use SHA-256 or a more robust algorithm, or a password hashing function (bcrypt, scrypt, Argon2, PBKDF2).
- Use authenticated encryption modes (GCM, CCM, EAX, OCB), or CBC only with an HMAC, never ECB; use RSA only with OAEP padding.
- Sign and verify JWTs with robust algorithms (`jwt.sign(…, { algorithm: 'HS256' })`, `jwt.verify(…, { algorithms: ['HS256'] })`); never use `none`.

#### Network And Transport Security
- Activate HSTS with a `max-age` of at least 15552000 seconds (preferably 31536000) and `includeSubDomains`.
- Never forward client IP addresses via proxies (`xfwd: true` in `http-proxy`).
- Verify server hostnames in TLS connections; never supply a vacant or permissive `checkServerIdentity`.
- Never hardcode IP addresses; read them from configuration. Exempt: loopback addresses (`127.0.0.0/8`), `0.0.0.0`, `255.255.255.255`, `2.5.<n>.<n>` OIDs, and the documentation address blocks (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`).
- Verify server certificates in TLS connections; never set `rejectUnauthorized: false`.
- Use encrypted protocols (`https`, `wss`, SSH, SFTP, SCP, FTPS, SMTP over TLS), never clear-text protocols (`http`, `ws`, `ftp`, `telnet`). Exempt: loopback addresses and `localhost`.
- Use TLS 1.2 or later; set `minVersion: 'TLSv1.2'` in Node.js and `SecurityPolicy.TLS_1_2` or `'Policy-Min-TLS-1-2-2019-07'` in AWS CDK.

#### Web Applications, Cookies And Headers
- Never permit mixed content; set the `block-all-mixed-content` or `upgrade-insecure-requests` Content Security Policy directive.
- Prevent MIME type sniffing with `X-Content-Type-Options: nosniff`.
- Never deactivate CSRF protection; apply anti-CSRF middleware to every state-changing route.
- Never deliver debug functionality in production; activate `errorhandler` only when `NODE_ENV === 'development'`.
- Never deactivate Content Security Policy fetch directives (`default-src`, `script-src`); set them restrictively with helmet.
- Set the `HttpOnly` flag on cookies (`httpOnly: true`).
- Never disclose technology fingerprints; deactivate `X-Powered-By` (`app.disable('x-powered-by')` or helmet `hidePoweredBy`).
- Set the `secure` flag on cookies (`secure: true`).
- Never permit every origin in CORS policies (`origin: '*'`, `Access-Control-Allow-Origin: *`); list authorised origins explicitly.
- Never redirect to URLs from user-controlled input; check them with a list of permitted destinations.
- Never reflect user-controlled input in HTTP responses without contextual encoding; escape values and set an appropriate `Content-Type`.
- Never construct server-side request URLs from user-controlled input; check destinations with a list of permitted hosts.
- Never insert user-controlled input into server-side request paths without encoding it (`encodeURIComponent()`), to prevent path traversal.
- Never construct CORS response headers from user-controlled input; compare the origin with a list of permitted origins.
- Never construct Content Security Policy headers from user-controlled input.
- Never deactivate the Content Security Policy `frame-ancestors` directive; restrict framing to authorised origins.
- Set a strict referrer policy (`no-referrer`).
- Verify remote scripts and stylesheets with SHA-384 or SHA-512 `integrity` attributes (Subresource Integrity).
- Never serve dot files statically; set `dotfiles: 'ignore'` or `'deny'` in `serve-static`.
- Never deactivate auto-escaping in template engines (Mustache `Mustache.escape = text => text`, Handlebars `noEscape: true`, markdown-it `html: true`).

#### Browser And Front-End Frameworks
- Verify `event.origin` in every `message` event listener, and specify an exact target origin, never `'*'`, in `postMessage()`.
- Invoke `window.open()` with `noopener` (and set `rel="noopener"` on links with `target="_blank"`) to deny the destination page access to the originating window.
- Never insert user-controlled input into the DOM via `innerHTML`, `outerHTML`, `document.write()`, or `insertAdjacentHTML()`; use `textContent` or sanitise the value.
- Never set `location`, `href`, or `window.open()` destinations from user-controlled input without checking them with a list of permitted destinations.
- Never request intrusive permissions (`geolocation`) without necessity; request them only in response to a user action.
- Never bypass Angular sanitisation (`bypassSecurityTrust*()` methods) on user-controlled values.

#### Cloud Infrastructure
- Never author resource policies that grant access to every principal (`AnyPrincipal`, `StarPrincipal`).
- Encrypt EBS volumes (`encrypted: true`).
- Activate S3 bucket versioning (`versioned: true`).
- Block public ACLs and policies on S3 buckets (`blockPublicAccess: BlockPublicAccess.BLOCK_ALL`).
- Encrypt RDS databases and clusters (`storageEncrypted: true`).
- Encrypt OpenSearch domains at rest (`encryptionAtRest: { enabled: true }`).
- Limit IAM policy permissions to specific resources; never use `resources: ['*']` with sensitive actions.
- Encrypt SageMaker notebook instances with a KMS key (`kmsKeyId`).
- Encrypt SNS topics with a KMS key (`masterKey`).
- Never grant public network access to cloud resources (`vpcSubnets: { subnetType: SubnetType.PUBLIC }`, `associatePublicIpAddress: true`, `publiclyAccessible: true`).
- Encrypt SQS queues (`encryption: QueueEncryption.SQS_MANAGED` or `sqsManagedSseEnabled: true`).
- Encrypt EFS file systems (`encrypted: true`).
- Never create public APIs without authorisation; set an `authorizationType` or authoriser on every API Gateway method.
- Restrict administration ports (22, 3389) to specific IP addresses; never expose them to `Peer.anyIpv4()` or `Peer.anyIpv6()`.
- Never grant S3 bucket access to all users or all authenticated users (`BucketAccessControl.PUBLIC_READ`, `BucketAccessControl.AUTHENTICATED_READ`).
- Restrict S3 bucket access to HTTPS (`enforceSSL: true`).
- Never grant all privileges in policies (`actions: ['*']`); grant only the actions required.
