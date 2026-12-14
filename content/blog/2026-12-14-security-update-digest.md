---
title: 'Security Update Digest: Overview of Recent Advisory Fixes, 2026 December'
date: '2026-12-14T00:00:00+01:00'
author: airween
---

Today we released mod_security2 2.9.16, libmodsecurity3 3.0.18 and ModSecurity-nginx 1.0.5. Together they fix 60 security advisories: 33 in mod_security2, 18 in libmodsecurity3 (three of them affect both engines) and 12 in the nginx connector.

<!--more-->

# Security Update Digest: Overview of Recent Advisory Fixes

Since the September releases our maintainers have kept auditing the code of both engines and the nginx connector. Most of the issues below were found by Anthropic's OSS Scanner; for those, the timeline shows the date of the scanner finding, the date we opened the advisory and the publication date. The others were reported by community members and fixed together with them; thank you all.

Huge thanks to [Felipe Zipitría](https://github.com/fzipi) for his enormous help, as always, and to [Hiroaki Nakamura](https://github.com/hnakamur) and [Tom Sommer](https://github.com/tomsommer) for their active contribution. Thanks also to everyone who helped with these releases in any way; unfortunately, there are too many of you to list here.

This digest lists each advisory only briefly: severity, affected versions, timeline, credits and the first paragraph of the advisory's summary. Follow the advisory link for the full details, proof of concept and workarounds. No CVE IDs were requested for these advisories.

Several fixes change behaviour that you may notice after upgrading (for example rules that now match input they missed before, or requests that are now rejected). Each of them has a "Behaviour change" note in the `CHANGES` file and in the release notes; please read them before upgrading.

The advisories in each section are listed by CVSS score, highest first.

## mod_security2

All advisories in this section are fixed in **mod_security2 2.9.16**: [release notes and downloads](https://github.com/owasp-modsecurity/ModSecurity/releases/tag/v2.9.16). GHSA-367x-ppw2-2mrv, GHSA-686g-x7hq-qvqf and GHSA-j87m-vm3f-93p4 also affect libmodsecurity3 and are listed in both sections.

### GHSA-9qx2-v93v-6hh8: redirect target macro-expanded twice lets clients read variables and environment, or crash the child

- **Severity:** CRITICAL (CVSS: 9.1)
- **Affected Versions:** `>= 2.7.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-9qx2-v93v-6hh8](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9qx2-v93v-6hh8)

**Summary:** mod_security2 expands the macros of a `redirect` target twice: once when the rule matches, and again when it builds the redirect response. If the target takes request data through a macro, for example `redirect:'http://www.example.com/login?return=%{REQUEST_URI}'`, a client can put `%{TX.name}`, `%{IP.name}` or `%{ENV.NAME}` into its request and gets the value back in the `Location` header, including environment variables of the Apache process. Sending `%{RULE.id}` instead crashes the child process that handles the request. No authentication is needed; the precondition is such a `redirect` rule in the site's configuration.

---

### GHSA-hp3h-r9fj-3r97: @rsub ignores SecPcreMatchLimit, allowing ReDoS on stream bodies

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `>= 2.6.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-hp3h-r9fj-3r97](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-hp3h-r9fj-3r97)

**Summary:** The `@rsub` operator ignores `SecPcreMatchLimit` and `SecPcreMatchLimitRecursion`, and it never sets `TX:MSC_PCRE_LIMITS_EXCEEDED`. On a site that uses `SecStreamInBodyInspection On` with an `@rsub` rule whose pattern has an open-ended repeat (for example `s/<!--.*?-->/x/`), a remote, unauthenticated client can keep an Apache worker at full CPU for 20 seconds with a 128 KB upload, and for more than 5 minutes with 512 KB. The same pattern under `@rx` is stopped at the configured limit at once. The same code also measures the rest of the body with `strlen()` before every match, which costs quadratic CPU with any `@rsub` pattern, and reads the body as a NUL-terminated string.

---

### GHSA-q8jp-jrgg-wq7w: NUL byte in request data causes out-of-bounds read and write on MATCHED_VARS and Lua

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `>= 2.5.0, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-q8jp-jrgg-wq7w](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-q8jp-jrgg-wq7w)

**Summary:** Several places in mod_security2 copy a variable value with `apr_pstrndup()`, which stops at the first NUL byte, and then keep using the value's full length on the short copy. A `%00` in request data therefore makes the module read, and in one case write, past a small pool allocation. On a server with `modsecurity.conf-recommended` and OWASP CRS v4.30.0 at paranoia level 1, one unauthenticated POST request reliably crashes an Apache child under the event or worker MPM. With Lua scripts that call `m.getvar()` / `m.getvars()` with transformations, the same request makes the transformation rewrite neighbouring memory, and with content injection (`append` / `prepend`) pool memory is returned to the client.

---

### GHSA-4hvv-h853-6gpm: out-of-bounds NUL write in FILES_TMP_CONTENT at twice the file length

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.9.7, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Justin Welenofsky](https://github.com/welenofsky)
- **Fixed by / Contributors:** [Justin Welenofsky](https://github.com/welenofsky), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-4hvv-h853-6gpm](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-4hvv-h853-6gpm)

**Summary:** When a rule inspects `FILES_TMP_CONTENT`, mod_security2 writes the terminating zero byte of each uploaded file's copy at twice the file length instead of at its end. A remote, unauthenticated client that can send a `multipart/form-data` upload thereby writes one zero byte out of bounds in the Apache child, at a distance it chooses with the size of the file. This crashes the child with a segmentation fault for many upload sizes, and with two files of chosen sizes it can clear a byte in the copy of another file, so that a signature rule on `FILES_TMP_CONTENT` lets the upload through. It applies where `FILES_TMP_CONTENT` is used together with `SecTmpSaveUploadedFiles On` or `SecUploadKeepFiles On` / `RelevantOnly`, in any engine mode including `DetectionOnly`. Neither `modsecurity.conf-recommended` nor OWASP CRS v4.30.0 uses `FILES_TMP_CONTENT`, but commercial rule sets do, and the crash has been seen in production, where every multipart upload of about 2 MB or more killed the child.

---

### GHSA-686g-x7hq-qvqf: XML request bodies with entity declarations leak memory when SecParseXmlIntoArgs is enabled

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.9.9, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-686g-x7hq-qvqf](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-686g-x7hq-qvqf)

**Summary:** When `SecParseXmlIntoArgs` is `On` or `OnlyArgs`, an XML request body whose DOCTYPE declares an internal general entity (`<!ENTITY a "">`) leaks memory in the server process. With libxml2 older than 2.13.0 every such body leaks; with libxml2 2.13.0 and later such a body leaks when the ARGS parser is stopped because the body has more elements than `SecArgumentsLimit`, or, with `OnlyArgs`, when the body is not well-formed. The second XML parser that fills `ARGS` is a SAX parser, but libxml2 still creates a document to keep the entity declarations in, and ModSecurity frees the parser without that document. A remote, unauthenticated client can grow an Apache worker by up to about 2.5 MB per request (about 20 times the bytes sent), memory that is returned only when the process exits. `SecParseXmlIntoArgs` is off by default and is not set by `modsecurity.conf-recommended` or by the OWASP CRS. ModSecurity v2 is affected since 2.9.9, libModSecurity v3 since 3.0.15.

---

### GHSA-6x99-5c86-65vm: NULL pointer dereference expanding %{RULE.*} or %{XML.*} macros in msg, logdata, tag or pause

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6x99-5c86-65vm](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6x99-5c86-65vm)

**Summary:** Since v2.9.8, a rule that uses a `%{RULE.…}` macro (for example `%{RULE.id}`) in its own `msg`, `logdata`, `tag` or `pause` crashes the Apache child process whenever a request matches it. In all v2 versions, the same happens with an `%{XML.…}` macro (for example `%{XML./root/item}`) in these fields, or in a `LogFormat`, once the request body has been parsed as XML. Any remote, unauthenticated client that can send a matching request triggers the crash, also in `DetectionOnly` mode. The crash is a NULL pointer read, not memory corruption, and the alert is never written to the error or audit log. Neither `modsecurity.conf-recommended` nor OWASP CRS v4.30.0 contains such a rule, so only configurations with a local rule of this form are affected.

---

### GHSA-gxgv-4gmx-22mh: NULL pointer dereference in the %{...}M log format item when no rule has run

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.6.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-02 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-gxgv-4gmx-22mh](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-gxgv-4gmx-22mh)

**Summary:** The `%{VARNAME}M` item that mod_security2 adds to Apache's `LogFormat` builds the variable in a memory pool that exists only after a rule has run in the transaction. When the access log line is written for a transaction in which no rule ran, the pool is NULL and the Apache child process crashes (SIGSEGV). A remote, unauthenticated client can cause this with one malformed request (for example a header line without a colon) on a site that has `%{...}M` in a log format and a local `ErrorDocument` for 400 or 414 that is proxied or served by a CGI script, as on a reverse proxy with `ProxyPass /`. With `%{...}M` in a log format, every request crashes the child after it has been answered when `SecRuleEngine Off` is set for the server, and also when the engine is on but no rule applies to the request.

---

### GHSA-7vh9-8384-6jwq: heap buffer overflow in stream input buffer on --enable-large-stream-input builds

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.9.3, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-7vh9-8384-6jwq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7vh9-8384-6jwq)

**Summary:** In ModSecurity v2 builds with `MSC_LARGE_STREAM_INPUT` (`./configure --enable-large-stream-input`), `modsecurity_request_body_to_stream()` sizes the first `STREAM_INPUT_BODY` buffer as `min(Content-Length, SecRequestBodyLimit)` and then copies the whole first piece of the body into it without comparing the two sizes. A remote, unauthenticated client can write up to about 8 KB of its own bytes past the end of a heap block with one `POST`, when `SecStreamInBodyInspection On` is set, an over-limit body is not rejected (`SecRequestBodyLimitAction ProcessPartial` or `SecRuleEngine DetectionOnly`) and `SecRequestBodyLimit` is below about 8 KB. On a normal build the httpd child aborts on that request.

---

### GHSA-cp56-gqwv-m4vq: NULL pointer dereference on MATCHED_VARS with SecCacheTransformations On

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.9.2, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-cp56-gqwv-m4vq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-cp56-gqwv-m4vq)

**Summary:** With `SecCacheTransformations On`, a remote, unauthenticated client can crash an Apache child process with a single ordinary request, and repeat it on every request. The server also needs a chained rule that targets `MATCHED_VARS` or `MATCHED_VARS_NAMES`; OWASP CRS v4.30.0 has such chains at paranoia level 1, so `GET /?x=base64_decode` is enough. The crash is a NULL pointer read; no memory is corrupted and nothing is disclosed.

---

### GHSA-jwhj-jp4f-rq9j: use-after-free in hook_error_log() when a module logs during request pool cleanup

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.1.0-rc7, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-04 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-jwhj-jp4f-rq9j](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-jwhj-jp4f-rq9j)

**Summary:** ModSecurity's error-log hook, `hook_error_log()`, can allocate from the transaction pool after that pool has been destroyed. This happens when another module logs a message for the request from a cleanup of the request pool. With mod_cgid this is the case when a CGI script keeps running more than 3 seconds after it received SIGTERM: an unauthenticated client can then crash the Apache child with one ordinary `GET`, and repeat it. The child is lost with every connection it was serving; the `SecRuleEngine` mode makes no difference.

---

### GHSA-m2x3-5856-wpc4: @validateHash accepts tampered signed links and crashes on crafted request values

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.7.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-04 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-m2x3-5856-wpc4](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-m2x3-5856-wpc4)

**Summary:** With the hash engine enabled (`SecHashEngine On`) and a `@validateHash` rule, two defects in the operator let an unauthenticated client defeat or crash it. A client that has one signed link can change the last character of its final value and the link still validates, so `/product_info?id=12` signed by ModSecurity also authorises `/product_info?id=125crypt=<hash>`, which applications that parse numbers leniently read as `id=125`. A single request whose inspected value starts with the hash parameter name, or whose request target cannot be hashed, aborts or crashes the Apache child, together with every connection it serves. Neither the hash engine nor `@validateHash` is enabled by `modsecurity.conf-recommended` or the OWASP CRS.

---

### GHSA-mc8m-ppq4-vwm8: IIS module buffers the whole response body without a limit

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.7.0, <= 2.9.15`
- **Timeline:** Advisory opened on 2026-11-30 | Published on 2026-12-14
- **Reported by:** [Ervin Hegedüs](https://github.com/airween), [A13501350](https://github.com/A13501350), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [A13501350](https://github.com/A13501350), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-mc8m-ppq4-vwm8](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-mc8m-ppq4-vwm8)

**Summary:** When `SecResponseBodyAccess` is `On`, the ModSecurity v2 IIS module reads the entire response body into memory before phase 4 runs, regardless of `SecResponseBodyLimit`, `SecResponseBodyLimitAction` and `SecResponseBodyMimeType`. A remote, unauthenticated client that requests a large static file makes the IIS worker process (`w3wp.exe`) allocate and fill a buffer of the full file size, and the module holds a process-wide lock while it does so. A file larger than the memory the worker can allocate makes it fail, and while one response is being buffered, ModSecurity processing of every other request in the same worker process waits. On a 32-bit build, the buffer size is truncated, which turns a response larger than 4 GiB into a heap buffer overflow.

---

### GHSA-pcw6-96vh-8cj4: quadratic CPU in SecStreamInBodyInspection via one-byte HTTP chunks

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.6.0-rc2, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-pcw6-96vh-8cj4](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-pcw6-96vh-8cj4)

**Summary:** With `SecStreamInBodyInspection On`, ModSecurity v2 appends each piece of the request body to the `STREAM_INPUT_BODY` buffer by copying the whole body received so far, twice, and growing the buffer by exactly the new piece. Apache hands every HTTP chunk to the module as a piece of its own, so a client that sends its body in one-byte chunks makes reading an N-byte body cost O(N²). A remote, unauthenticated client can keep a worker thread at 100% of a core for minutes with one request that stays inside every configured limit, triggers no rule and is answered normally. This affects the default build (configured without `--enable-large-stream-input`).

---

### GHSA-q75x-f9fj-wfrh: @rx with a macro pattern and capture crashes the Apache child on a match that ends before it starts

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.9.8, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-q75x-f9fj-wfrh](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-q75x-f9fj-wfrh)

**Summary:** A remote, unauthenticated client can crash the Apache child that handles its request with one small request, when the server has a rule that puts client-controlled data into an `@rx` pattern through a `%{...}` macro and also uses the `capture` action. `@rx` copies the whole match with the length `end - start` and does not check its sign; `\K` inside a lookahead can make the PCRE library report a match that starts after its end, and the length -1 becomes `SIZE_MAX`. With a threaded MPM, every other request in flight in that child is lost as well. The result is denial of service, not a controlled memory write. Releases since v2.9.8 are affected.

---

### GHSA-vcj8-7765-996h: SecHashEngine double free on over-limit response denied in phase 4 or proxied

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.7.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-vcj8-7765-996h](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vcj8-7765-996h)

**Summary:** With the hash engine (`SecHashEngine On`) enabled, a `text/html` response larger than `SecResponseBodyLimit` that is denied by a phase 4 rule, or that is fetched through a `proxy` action, makes ModSecurity free the parsed HTML document twice. glibc aborts the Apache child on every attempt. Whoever controls the response content can trigger it: the backend, or a client who can make the application return a large page that an outbound rule blocks. Under the worker or event MPM the whole child exits, with all requests it was serving.

---

### GHSA-w2c5-99hf-xvc4: quadratic CPU and memory in SecCookieFormat 1 parser via repeated $ cookie keywords

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.1.0-rc7, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-w2c5-99hf-xvc4](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-w2c5-99hf-xvc4)

**Summary:** With `SecCookieFormat 1`, the version 1 cookie parser `parse_cookies_v1()` builds a new name for every cookie whose name starts with `$`, by copying the name of the preceding cookie. Nothing limits how many `$` entries may follow one cookie, so a single `Cookie` header produces cookie names whose total size grows with the square of the header length. A remote, unauthenticated client can make one Apache worker spend about 14 s of CPU and about 555 MB of memory on one 8 KB request when rules inspect cookies (measured with the OWASP CRS). The default `SecCookieFormat 0` is not affected.

---

### GHSA-w3r8-946w-f7c2: Use-after-free of `msr->r` in `apache2_exec()` via PATH_INFO sub-request (remote worker crash)

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.5.0, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-10-31 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Michal Brngal](https://github.com/fajxo)
- **Fixed by / Contributors:** [Michal Brngal](https://github.com/fajxo), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-w3r8-946w-f7c2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-w3r8-946w-f7c2)

**Summary:** In ModSecurity v2 (mod_security2 for Apache), `apache2_exec()` can leave the transaction's `msr->r` pointing at a destroyed Apache sub-request. `apache2_exec()` runs `@inspectFile` and the `exec` action. Every later use of `msr->r` in that transaction reads or writes freed pool memory.

---

### GHSA-269h-m99f-jggq: use-after-free in @rsub with a macro pattern across concurrent requests

- **Severity:** HIGH (CVSS: 7.0)
- **Affected Versions:** `>= 2.6.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-02 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-269h-m99f-jggq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-269h-m99f-jggq)

**Summary:** An `@rsub` rule whose pattern contains a macro (`%{...}`) compiles its regex for each request and stores it in the rule, which all threads of an Apache child process share. On Apache with a threaded MPM (worker or event), a request that is still rewriting its body then continues with the regex of another request, also after that request has ended and its memory has been freed. With two overlapping ordinary requests, a remote, unauthenticated client can crash the Apache child process (SIGSEGV), which drops every connection it serves. When the child does not crash, a body can be rewritten with another request's pattern or left partly unrewritten. This needs `SecStreamOutBodyInspection On` or `SecStreamInBodyInspection On` and such an `@rsub` rule; the macro does not have to contain request data. The prefork MPM is not affected.

---

### GHSA-p2ph-88xv-4v43: use-after-free and mix-up of redirect/proxy targets across threads (Apache worker/event, IIS)

- **Severity:** HIGH (CVSS: 7.0)
- **Affected Versions:** `>= 2.1.0-rc7, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-p2ph-88xv-4v43](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-p2ph-88xv-4v43)

**Summary:** On Apache with a threaded MPM (worker or event), the `redirect:` and `proxy:` actions store the per-request target in the rule, which is shared by all threads of the child process. Concurrent requests that match the same rule can therefore use each other's target, and read it after the other request's memory pool has been destroyed. A remote, unauthenticated client that can make such a rule match, with a few parallel connections, can occasionally crash Apache child processes (SIGSEGV), get other clients redirected to a target built from its own request data, or receive a target built from another client's request. The prefork MPM is not affected.

---

### GHSA-3pxc-86jm-rhmj: use-after-free in gsb_db_create() makes @gsbLookup miss listed URLs or crash

- **Severity:** MEDIUM (CVSS: 6.5)
- **Affected Versions:** `>= 2.6.1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-3pxc-86jm-rhmj](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-3pxc-86jm-rhmj)

**Summary:** The loader for the `SecGsbLookupDB` database stores pointers into a buffer that it frees right after loading. Where an operator uses `SecGsbLookupDB` with a `@gsbLookup` rule, any remote client that sends a URL that is on the list makes the Apache worker read freed heap memory. Depending on how that memory has been reused, some or all listed URLs silently stop matching, so the block list fails open. With a large database (observed above about 32 MB with glibc; the threshold depends on the allocator), every such request crashes the Apache child instead.

---

### GHSA-3p8c-f4gh-qmr2: the hash engine leaks the HTML tree of every response when no link-hashing method applies

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `>= 2.7.0, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-04 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-3p8c-f4gh-qmr2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-3p8c-f4gh-qmr2)

**Summary:** When the hash engine is enabled and no link-hashing method applies to a response, ModSecurity v2 leaks the libxml2 parse tree of every `text/html` response it buffers, about 20 times the page size per request, for the life of the Apache worker. Any unauthenticated client that can fetch an HTML page can grow a worker's memory with plain GET requests. The affected configuration is `SecHashEngine On` and `SecStreamOutBodyInspection On`, with no `HashHref`, `HashFormAction`, `HashIframeSrc` or `HashFrameSrc` method in the context that serves the page: for example redirect-only signing (`HashLocation` alone), the engine on with no method at all, or body methods scoped to a `<Location>` while the engine is on server-wide. The hash engine is off by default and is not enabled by `modsecurity.conf-recommended` or the CRS. The leak dates from the introduction of the hash engine (v2.7.0).

---

### GHSA-fh6q-9qf9-qj72: t:cmdLine stops at the first NUL byte, hiding the rest of the value from rules

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `>= 2.6.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-fh6q-9qf9-qj72](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-fh6q-9qf9-qj72)

**Summary:** The `t:cmdLine` transformation stops at the first NUL byte of a value. A remote, unauthenticated client can put one NUL byte (`%00`) in a parameter and so hide the rest of the value from every rule that uses `t:cmdLine`. No error flag is set and nothing is logged. With the OWASP CRS at its defaults such a request is still denied by the separate NUL-byte rule 920270, but rule sets without such a check, such as an operator's own `t:cmdLine` rules or the CRS with rule 920270 removed or excluded for the parameter, let the payload through.

---

### GHSA-2wgm-6fw5-w2jj: @ipMatch / @ipMatchFromFile abandon the rule on a value that is not an IP address, so a client can skip an address blocklist or allow-list

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 2.8.0, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-04 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-2wgm-6fw5-w2jj](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2wgm-6fw5-w2jj)

**Summary:** When the value that `@ipMatch` or `@ipMatchFromFile` inspects is not an IP address, ModSecurity v2 treats it as an operator error and abandons the rule. The later targets of the rule are not checked, and a negated rule (`!@ipMatch`) does not fire. A client that can put such a value into a target, for example `X-Forwarded-For: unknown`, gets past a site rule like `SecRule REQUEST_HEADERS:X-Forwarded-For|REMOTE_ADDR "@ipMatch <blocklist>"`: `REMOTE_ADDR` is never compared. A `!@ipMatch` allow-list on a forwarding header lets such a request through. A NUL byte in the value has a related effect: only the part before it is parsed, so `10.0.0.1%00x` is checked as `10.0.0.1` and passes a `!@ipMatch 10.0.0.0/8` allow-list. The site rules in question are not part of `modsecurity.conf-recommended` or the CRS. The behaviour dates from 2.8.0; before it, a value that is not an address is a non-match, as it is in libModSecurity v3. libModSecurity v3 has the NUL-byte effect too; it is fixed in libModSecurity 3.0.18, released on the same day.

---

### GHSA-367x-ppw2-2mrv: t:normalizePath and t:normalizePathWin drop path segments that only end in "..", allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-04 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-367x-ppw2-2mrv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-367x-ppw2-2mrv)

**Summary:** The path transformations `t:normalizePath` and `t:normalizePathWin` (also spelled `normalisePath` / `normalisePathWin`) treat a path segment that merely ends in two dots as a reference to the parent directory. They remove it together with everything after the last slash: `/etc/passwd..` becomes `/etc`, `C:\windows\win.ini..` becomes `C:/windows`, `x;cat /etc/passwd #..` becomes `x;cat /etc`, and a value with no slash, such as `Thanks..`, becomes empty. The backend still receives the original value. A remote, unauthenticated client can therefore hide a file name or a payload from every rule that uses these transformations by appending `..`. With `modsecurity.conf-recommended` and the OWASP CRS (v4.30) at paranoia level 1, `file=C:\windows\win.ini`, `host=x;cat /etc/passwd #` and `url=file:///etc/passwd` are blocked (930120, 932160), and the same values with `..` appended are passed with no rule match.

---

### GHSA-c6wv-j462-v962: requests httpd fails before inspection reach a local ErrorDocument uninspected

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 2.5.0, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-c6wv-j462-v962](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-c6wv-j462-v962)

**Summary:** When Apache httpd fails a request before ModSecurity v2 has inspected it and serves a local `ErrorDocument` for the error, the handler behind that error document receives the client's request, but ModSecurity does not inspect it. If httpd fails the request before the fixups hook (for example a 404 for `%2F` in the path), phase 2 is skipped: no phase 2 rule runs, including the rule with which the OWASP CRS blocks (949110). If httpd fails it while it reads the request (for example a 400 for an HTTP/1.1 request without `Host`), ModSecurity creates no transaction at all: no rule runs and nothing is logged. A remote, unauthenticated client can so deliver any payload in the URL, query string, headers, cookies or body to the error handler. This needs a local `ErrorDocument` whose handler reads the request (CGI, PHP, a proxied URL); static error pages are not affected. The test dates from 2.5.0.

---

### GHSA-577v-7m83-pq35: ProcessPartial buffers the whole response despite SecResponseBodyLimit

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `>= 2.5.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-577v-7m83-pq35](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-577v-7m83-pq35)

**Summary:** With `SecResponseBodyLimitAction ProcessPartial`, as shipped in `modsecurity.conf-recommended`, `SecResponseBodyLimit` does not bound how much of a response mod_security2 buffers on Apache. An unauthenticated client that requests a large response of an inspected MIME type makes the Apache worker hold the entire response body in memory before the first byte is sent. This applies when the response comes from mod_cgi, mod_cgid or mod_proxy_scgi, or is a static file served with `EnableMMAP Off`. The result is per-request memory use far beyond the configured limit, which parallel requests multiply.

---

### GHSA-gqr8-pcqh-5qrg: @rsub d flag does not escape * | ^ $ { }, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `>= 2.6.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-02 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-gqr8-pcqh-5qrg](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-gqr8-pcqh-5qrg)

**Summary:** The `d` flag of `@rsub` is meant to make request data that a macro puts into the pattern match literally. It escapes only `+ . [ ] ( ) ? /` and the backslash. `* | ^ $ { }` stay regex syntax, a backspace or vertical tab becomes `\b` or `\v`, which the regex engine reads as a word boundary and as any vertical white space, and a NUL byte ends the pattern. A remote, unauthenticated client that puts one of these characters into the quoted data defeats the rule: the substitution silently does not happen. With a rule pair that removes reflected markup from responses, `*<script>alert(1)</script>` reaches the browser unchanged. With `|` or `*` the data can also make the pattern match the empty string, which in ModSecurity 2.9.15 and earlier puts the worker into an endless loop that keeps allocating memory. Only sites with their own `@rsub` rule that uses a macro in the pattern and the `d` flag are affected; neither `modsecurity.conf-recommended` nor the OWASP CRS contains such a rule.

---

### GHSA-hhp7-5f32-7h29: @ipMatch writes a non-address value unescaped into its log message, so a client can add lines to its audit log record

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `>= 2.8.0, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-05 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-hhp7-5f32-7h29](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-hhp7-5f32-7h29)

**Summary:** When the value `@ipMatch` inspects is not an IP address, ModSecurity v2 logs `IPmatch: bad IPv4/IPv6 specification "<value>".` at level 1 with the value copied raw. Level 1 messages go to the error log, to the debug log and to part H of the native audit log, and make the transaction relevant. A line feed in the value starts a new line in the debug log and in part H (the Apache 2.4 error log escapes it itself, so there only a quote gets through), so a client can add lines of its choice to its own audit log record, such as a forged `Message:` alert with any rule id or an `Action: Intercepted` line, while the request was served with 200. This needs a site rule that applies `@ipMatch` to a value that can carry a line feed (`ARGS`, or a request body field); CRS only applies it to `REMOTE_ADDR`. With a header target only a quote gets through, which can forge fields on the same line. `@ipMatchFromFile` writes the same message only to the debug log (at levels 4 and 9). The JSON audit log format is not affected. The raw value dates from 2.8.0.

---

### GHSA-jfmr-g9mh-q72j: quadratic CPU in JSON request body processor via one-byte HTTP chunks

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `>= 2.8.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-jfmr-g9mh-q72j](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-jfmr-g9mh-q72j)

**Summary:** The JSON request body processor passes every piece of the body to `yajl_parse()` as it arrives, and with `Transfer-Encoding: chunked` the client decides how large each piece is. yajl re-reads an unfinished token from its first byte on every call, so a long JSON string sent in one-byte chunks costs time quadratic in its length. Any client that can send a `POST` with `Content-Type: application/json` to a server using `modsecurity.conf-recommended` can make the worker spend about 6 s of CPU (about 19 s with `\n` escape sequences) on a single 0.79 MB request that stays inside every configured limit, is answered normally and leaves nothing in the error or audit log. The same document sent in ordinary chunks costs under 0.01 s.

---

### GHSA-qj4c-fqw9-v2fj: MATCHED_VAR not NUL-terminated, @ipMatch over-reads and fails open

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `>= 2.5.0, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-qj4c-fqw9-v2fj](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-qj4c-fqw9-v2fj)

**Summary:** The value of `MATCHED_VAR` is handed to operators without a NUL terminator when the rule has no transformation. `@ipMatch`, `@ipMatchFromFile` and `@geoLookup` read their target as a C string, so they read past the value into adjacent pool memory. For `@ipMatch` and `@ipMatchFromFile` the address is then rejected as malformed and the rule is skipped instead of matching. A remote client can therefore get a listed IP address past a site rule that applies these operators to `MATCHED_VAR`.

---

### GHSA-vqfv-73j7-qw33: JSON audit log writes a NUL byte past a full request body chunk

- **Severity:** MEDIUM (CVSS: 4.8)
- **Affected Versions:** `>= 2.9.1-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Robin Larsson](https://github.com/drzobin)
- **Fixed by / Contributors:** [Robin Larsson](https://github.com/drzobin), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-vqfv-73j7-qw33](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vqfv-73j7-qw33)

**Summary:** With `SecAuditLogFormat JSON`, mod_security2 writes one zero byte just past an 8192-byte heap block when it logs a request body that fills a whole storage chunk. Any client can trigger it with an audited request whose body is at least 8192 bytes and is not `application/x-www-form-urlencoded` (for example JSON, XML or plain text, or multipart when audit log part C is logged). The same code also cuts each logged request body chunk at its first NUL byte (for a urlencoded body, everything after the NUL), so content behind a NUL that the rules still see and match is missing from the JSON audit record. The JSON audit log cuts the logged response body (part `E`) at its first NUL byte in the same way; there is no memory error on that path.

---

### GHSA-j87m-vm3f-93p4: @pm, @pmFromFile and @pmf miss listed phrases due to wrong Aho-Corasick fail links, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-11-17 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-j87m-vm3f-93p4](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-j87m-vm3f-93p4)

**Summary:** The Aho-Corasick matcher behind `@pm`, `@pmFromFile` and `@pmf` builds wrong fail links, so these operators report "no match" for some inputs that do contain a listed phrase, with no error and nothing in the logs. A remote, unauthenticated client can place a phrase directly after the beginning of another, overlapping phrase of the same (public) list and pass the rule. With `modsecurity.conf-recommended` and CRS v4.30.0 at paranoia level 1, `GET /?file=app/etc/env.php` passes rule 930120 and `GET /app/config/parameters.yml` passes rule 930130, while `x/etc/env.php` and `/config/parameters.yml` are blocked. Both ModSecurity v2 and libModSecurity v3 are affected. In v3 a second defect in the same matcher makes any phrase that contains the byte 0xFF never match where `char` is signed, and with some C libraries (such as musl) any phrase that contains a byte from 0x80 up.

---

### GHSA-3968-x6q8-p2hf: phase 4 deny under ProcessPartial still sends the denied response body

- **Severity:** LOW (CVSS: 3.7)
- **Affected Versions:** `>= 2.6.0-rc1, <= 2.9.15`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-01 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-3968-x6q8-p2hf](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-3968-x6q8-p2hf)

**Summary:** When a phase 4 rule denies a response that is larger than `SecResponseBodyLimit` under `SecResponseBodyLimitAction ProcessPartial`, mod_security2 on Apache logs `Access denied` but still sends the denied response body to the client. The client receives the deny status line, then the page the rule matched, then Apache's error document. Any client that can fetch such a response with a plain `GET` receives the content the outbound rules are meant to withhold, such as SQL errors, stack traces or source code. The body settings involved are those of `modsecurity.conf-recommended`, with `SecRuleEngine On`.

## libmodsecurity3

All advisories in this section are fixed in **libmodsecurity3 3.0.18**: [release notes and downloads](https://github.com/owasp-modsecurity/ModSecurity/releases/tag/v3.0.18).

### GHSA-36c5-qm92-2fc5: setsid/setuid/initcol collection keys are woven unescaped into a live PCRE pattern for the SESSION/USER/IP :/regex/ selector, letting attacker-controlled data match other clients' entries in the shared collection store

- **Severity:** HIGH (CVSS 4.0: 8.2)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** Advisory opened on 2026-09-18 | Published on 2026-12-14
- **Reported by:** [kta1kri](https://github.com/kta1kri)
- **Fixed by / Contributors:** [kta1kri](https://github.com/kta1kri), [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-36c5-qm92-2fc5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-36c5-qm92-2fc5)

**Summary:** ModSecurity's `setsid`/`setuid`/`initcol` actions store an attacker-influenceable, fully macro-expanded string as the collection key for the `SESSION`/`USER`/`IP`/`GLOBAL`/`RESOURCE` persistent-collection mechanism, with no escaping. When a rule later reads that same collection via the documented `:/regex/` dict-element selector (e.g. `SESSION:/some_pattern/`), the collection key is concatenated directly into the string that gets compiled as a live PCRE pattern and matched against **every entry currently stored for that collection type across every client the worker process has ever handled** — not scoped to the requesting client's own key in any way. An attacker who controls their own `setsid`/`setuid`/`initcol` key value (a completely standard idiom, `setsid:%{REQUEST_COOKIES.sessionid}`) can inject PCRE metacharacters into it, causing the resulting scan to match and return other clients' persisted collection values, or to supply a malformed pattern that's never checked for a compile error before being used in a match call.

---

### GHSA-chwp-3pfw-qxhq: Request and response bodies are buffered without bound when access or the engine is off or no body limit is set

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 3.0.0, <= 3.0.17`
- **Timeline:** Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** [Tom Sommer](https://github.com/tomsommer)
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-chwp-3pfw-qxhq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-chwp-3pfw-qxhq)

**Summary:** `Transaction::appendResponseBody()` copies every response chunk the connector passes in into the transaction's in-memory buffer, whether or not response body access is enabled, and an unset `SecResponseBodyLimit` means no limit at all. A configuration without `SecResponseBodyLimit` and without `SecResponseBodyMimeType` (the library defaults, and common when response inspection is switched off) therefore keeps the complete body of every response in worker memory until the transaction ends. A remote client that requests large responses concurrently can exhaust the worker's memory.

---

### GHSA-7hxp-rxw5-4wmh: ModSecurity Multipart Parser: Unbounded Memory Amplification via Re-parsed Content-Disposition

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** Advisory opened on 2026-11-10 | Published on 2026-12-14
- **Reported by:** [smaeljaish771](https://github.com/smaeljaish771)
- **Fixed by / Contributors:** [smaeljaish771](https://github.com/smaeljaish771), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7hxp-rxw5-4wmh](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7hxp-rxw5-4wmh)

**Summary:** A remote, unauthenticated client can trigger this by sending a `multipart/form-data` request whose `Content-Disposition` header fails after a large `name` value and is followed by many CRLF blank lines, all within the recommended `SecRequestBodyLimit`. Each blank line re-parses the same header and appends another `MULTIPART_NAME` entry holding a full copy of the `name` value, so a small body grows into a much larger heap footprint. The behavior was checked on the latest commit.

---

### GHSA-67wx-88wj-22fj: @rxGlobal loops for ever, or takes quadratic time, on zero-length and \K matches

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 3.0.5, <= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-67wx-88wj-22fj](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-67wx-88wj-22fj)

**Summary:** `@rxGlobal` searches the same zero-length match again and again when the pattern can match the empty string after the point where a scan starts (a bare lookahead, `$`, `\b`, `\s*$`). A remote, unauthenticated client can tie up a worker for 5 to 29 seconds of CPU with one request body of about 128 KB, and the cost grows with the square of the input size. With `\K` before a part that can be empty (for example `id=\K\d*`), a request as small as `GET /?id=` never returns: memory grows until the process aborts on `std::bad_alloc` or is killed. A `\K` inside a lookaround can make the loop endless too, also on a non-empty match. When the pattern comes from the request through a `%{...}` macro, the client can choose such a pattern itself. `SecPcreMatchLimit` bounds none of these cases. The bug dates from v3.0.5, where `@rxGlobal` was added.

---

### GHSA-686g-x7hq-qvqf: XML request bodies with entity declarations leak memory when SecParseXmlIntoArgs is enabled

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 3.0.15, <= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-686g-x7hq-qvqf](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-686g-x7hq-qvqf)

**Summary:** When `SecParseXmlIntoArgs` is `On` or `OnlyArgs`, an XML request body whose DOCTYPE declares an internal general entity (`<!ENTITY a "">`) leaks memory in the server process. With libxml2 older than 2.13.0 every such body leaks; with libxml2 2.13.0 and later such a body leaks when the ARGS parser is stopped because the body has more elements than `SecArgumentsLimit`, or, with `OnlyArgs`, when the body is not well-formed. The second XML parser that fills `ARGS` is a SAX parser, but libxml2 still creates a document to keep the entity declarations in, and ModSecurity frees the parser without that document. A remote, unauthenticated client can grow an Apache worker by up to about 2.5 MB per request (about 20 times the bytes sent), memory that is returned only when the process exits. `SecParseXmlIntoArgs` is off by default and is not set by `modsecurity.conf-recommended` or by the OWASP CRS. ModSecurity v2 is affected since 2.9.9, libModSecurity v3 since 3.0.15.

---

### GHSA-p77v-w499-wwqp: MATCHED_VAR origins accumulate across matches, quadratic CPU time per request under CRS

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-11-15 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-p77v-w499-wwqp](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-p77v-w499-wwqp)

**Summary:** `MATCHED_VAR` and `MATCHED_VAR_NAME` keep one origin record for every operator match of the whole transaction, not only for the last match, and every read of either variable copies the complete list. A rule that reads one of them for each of its matches therefore costs CPU time quadratic in the number of matches. With `modsecurity.conf-recommended` and the CRS at paranoia level 1, one unauthenticated request with a crafted body inside the default limits keeps a worker busy for about 10 s of CPU, against about 1 s for a harmless body of the same size. With the fix, the same request costs about 3 s; the rest is the regular cost of evaluating and logging its matches. The cost is the same in `DetectionOnly`.

---

### GHSA-qf32-9h56-9jp3: AnchoredSetVariable::resolve() is quadratic in the size of the collection, many cookies cost seconds of CPU per request

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-10 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Tom Sommer](https://github.com/tomsommer)
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Mehmet Eren Güneş](https://github.com/MeGunes), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-qf32-9h56-9jp3](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-qf32-9h56-9jp3)

**Summary:** When a rule targets a whole collection, libModSecurity v3 copies its values into the result list one at a time, each at the front, so a collection of n values costs n²/2 pointer moves for every such rule. The number of cookies in a request is not limited by any ModSecurity setting, and two header bytes (`a;`) make one cookie. One bodiless 32 KB `GET` request with four `Cookie` lines of `a;a;a;…` (16 000 cookies) costs about 4.9 s of CPU under `modsecurity.conf-recommended` with CRS v4.30.0 at paranoia level 1, no rule matches, and the request is answered 200. A request of the same size with ordinary cookies costs 0.016 s. The defect is in every v3 release since 3.0.0-rc1. ModSecurity v2 is not affected.

---

### GHSA-q794-hcfq-9599: regex exclusions in SecRuleUpdateTargetById/ByTag/ByMsg ignore the collection, so a payload in another collection under a matching key is not inspected

- **Severity:** MEDIUM (CVSS: 6.8)
- **Affected Versions:** `>= 3.0.4, <= 3.0.17`
- **Timeline:** Advisory opened on 2026-10-26 | Published on 2026-12-14
- **Reported by:** [Felipe Zipitría](https://github.com/fzipi), [Kirill Nikolaev](https://github.com/kirillnikolaev-medihive)
- **Fixed by / Contributors:** [Felipe Zipitría](https://github.com/fzipi), [Kirill Nikolaev](https://github.com/kirillnikolaev-medihive), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-q794-hcfq-9599](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-q794-hcfq-9599)

**Summary:** In libModSecurity v3, a regular-expression exclusion added with `SecRuleUpdateTargetById`, `SecRuleUpdateTargetByTag` or `SecRuleUpdateTargetByMsg` ignores the collection it names. The exclusion removes every target whose **key** matches the regex, in any collection. For example, an exclusion meant for a cookie also stops the rule from inspecting a query argument with the same name.

---

### GHSA-j26w-g42c-6wqm: data race in whoAmI() frees the version string while a JSON audit record is copying it, on multi-threaded connectors

- **Severity:** MEDIUM (CVSS: 6.5)
- **Affected Versions:** `>= 3.0.1, <= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-05 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-j26w-g42c-6wqm](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-j26w-g42c-6wqm)

**Summary:** In libModSecurity v3, `ModSecurity::whoAmI()` filled its cached version string on first use, without a lock, and its only request-time caller inside the library is the JSON audit log writer. In a connector that runs transactions of one `ModSecurity` instance on several threads, the first two audit records written at the same moment race on that string: one thread frees the buffer that the other is copying into its record. The record then holds a NUL byte or freed heap data in place of `"modsecurity":"ModSecurity v3.x.y (…)"` and is not valid JSON. With three or more threads, the same buffer can be freed twice, which aborts the host process. Releases from v3.0.1 to v3.0.17 are affected.

---

### GHSA-77pg-9cpm-6q99: `@geoLookup` crashes the worker when a legacy GeoIP City record has a region code without a name

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `>= 3.0.0, <= 3.0.17`
- **Timeline:** Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** [Tom Sommer](https://github.com/tomsommer)
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-77pg-9cpm-6q99](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-77pg-9cpm-6q99)

**Summary:** With the legacy GeoIP backend (libGeoIP, `WITH_GEOIP`) and a City-edition database loaded through `SecGeoLookupDb`, `@geoLookup` builds a `std::string` from the return value of `GeoIP_region_name_by_code()` without checking it for NULL. libGeoIP returns NULL for every country/region pair that is not in its compiled-in table. libstdc++ then throws `std::logic_error` ("basic_string: construction from null is not valid"), nothing on the rule evaluation path catches it, and the web server worker aborts. With libc++ the NULL pointer is dereferenced.

---

### GHSA-2h3m-xwfc-8qw3: Phase 4 rules are skipped when the response body is not inspected

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 3.0.0, <= 3.0.17`
- **Timeline:** Advisory opened on 2026-12-09 | Published on 2026-12-14
- **Reported by:** [Tom Sommer](https://github.com/tomsommer)
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-2h3m-xwfc-8qw3](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2h3m-xwfc-8qw3)

**Summary:** `Transaction::processResponseBody()` returns before `RulesSet::evaluate(ResponseBodyPhase)` when `SecResponseBodyAccess` is not On, or when the response Content-Type is not in `SecResponseBodyMimeType`. Every `phase:4` rule is then skipped for that response, including rules that never read the body: rules on `RESPONSE_HEADERS`, `RESPONSE_STATUS` or `TX`, and outbound anomaly enforcement such as CRS rule 959100, which blocks on scores accumulated in phase 3. Nothing in the logs above debug level 4/5 shows the skip.

---

### GHSA-367x-ppw2-2mrv: t:normalizePath and t:normalizePathWin drop path segments that only end in "..", allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-04 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-367x-ppw2-2mrv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-367x-ppw2-2mrv)

**Summary:** The path transformations `t:normalizePath` and `t:normalizePathWin` (also spelled `normalisePath` / `normalisePathWin`) treat a path segment that merely ends in two dots as a reference to the parent directory. They remove it together with everything after the last slash: `/etc/passwd..` becomes `/etc`, `C:\windows\win.ini..` becomes `C:/windows`, `x;cat /etc/passwd #..` becomes `x;cat /etc`, and a value with no slash, such as `Thanks..`, becomes empty. The backend still receives the original value. A remote, unauthenticated client can therefore hide a file name or a payload from every rule that uses these transformations by appending `..`. With `modsecurity.conf-recommended` and the OWASP CRS (v4.30) at paranoia level 1, `file=C:\windows\win.ini`, `host=x;cat /etc/passwd #` and `url=file:///etc/passwd` are blocked (930120, 932160), and the same values with `..` appended are passed with no rule match.

---

### GHSA-vgfq-qpqm-wp66: FILES_TMP_CONTENT drops the line breaks of an uploaded file, so a rule on it can be bypassed

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-05 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-vgfq-qpqm-wp66](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vgfq-qpqm-wp66)

**Summary:** In libModSecurity v3, `FILES_TMP_CONTENT` holds an uploaded file without the line breaks inside it: every CR/LF and bare LF that ends a line of the file is missing from the variable, while the temporary file, `FILES_SIZES` and the application behind the WAF keep them. A client can get an uploaded file past a rule on `FILES_TMP_CONTENT` by putting a line break inside the pattern the rule looks for: `<?php\r\neval($_POST[1]);` is inspected as `<?phpeval($_POST[1]);`, so `@rx \beval\s*\(` does not match. This affects only deployments that set `SecUploadKeepFiles On` or `SecTmpSaveUploadedFiles On` (without them the variable is empty) and have their own rule on `FILES_TMP_CONTENT`; neither `modsecurity.conf-recommended` nor the CRS does either. Every libModSecurity 3.x release is affected. It is the file-part counterpart of GHSA-rcw9-2f5r-7p88 (CVE-2026-52747), which fixed the same loss for form fields in 3.0.16.

---

### GHSA-vpmv-338m-22vx: Multipart body inspection bypass via empty `Content-Type` boundary in ModSecurity v3

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** Advisory opened on 2026-10-11 | Published on 2026-12-14
- **Reported by:** [Ervin Hegedüs](https://github.com/airween)
- **Fixed by / Contributors:** [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween), [Hiroaki Nakamura](https://github.com/hnakamur)
- **GitHub Advisory:** [GHSA-vpmv-338m-22vx](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vpmv-338m-22vx)

**Summary:** The ModSecurity v3 multipart parser silently skips all request-body processing when the `Content-Type` header carries an empty `multipart/form-data` boundary (`boundary=""` or `boundary=`). No part is parsed, so `ARGS`, `ARGS_POST`, `FILES` and the `MULTIPART_*` collections stay empty, and no error is signalled: for the PoC request, `REQBODY_ERROR`, `MULTIPART_STRICT_ERROR` and the other `MULTIPART_*` flags remain `0`, and `REQBODY_ERROR_MSG` is empty. The recommended rules 200002 and 200003, which are meant to catch malformed bodies, therefore do not fire. If the backend still parses such a body (PHP does), its contents reach the application while escaping body inspection.

---

### GHSA-w9w4-g8f2-6x2w: on builds without libxml2 or YAJL, XML and JSON request bodies pass uninspected

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-06 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-w9w4-g8f2-6x2w](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-w9w4-g8f2-6x2w)

**Summary:** On a libModSecurity v3 built without libxml2, a request body with an XML content type passes uninspected: `ctl:requestBodyProcessor=XML` is accepted, the body is never parsed, and `REQBODY_ERROR` is reported as `0`. The `XML` variable stays empty, so rules on `XML:/*` (among them the OWASP CRS SQL injection, XSS and RCE rules) have nothing to inspect, and rule 200002 of `modsecurity.conf-recommended`, which rejects a body that could not be parsed, does not fire either. A remote client can get a payload past the recommended configuration plus the CRS by sending it as XML. The same holds for JSON bodies on a build without YAJL. Builds with both libraries, the default, are not affected.

---

### GHSA-xf4x-wc54-3v5x: @ipMatch / @ipMatchFromFile compare only the part of a value before a NUL byte, so a client can pass an address allow-list

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-05 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-xf4x-wc54-3v5x](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-xf4x-wc54-3v5x)

**Summary:** `@ipMatch`, `@ipMatchFromFile` and `@ipMatchF` in libModSecurity v3 compare only the part of the inspected value before its first NUL byte. A client that sends a listed address followed by a NUL byte and further bytes, for example `10.0.0.5%00@169.254.169.254` in a query argument, gets past a site rule that restricts a parameter to listed addresses, such as `SecRule ARGS:host "!@ipMatch 10.0.0.0/24" "...,deny"`. The NUL and the bytes after it stay in the value the application receives. The site rules in question are not part of `modsecurity.conf-recommended` or the CRS. Every libModSecurity 3.x release is affected. ModSecurity v2 has the same NUL-byte effect; it is fixed in v2.9.16 (GHSA-2wgm-6fw5-w2jj), released on the same day.

---

### GHSA-9346-fcqm-h4vp: log forging in the error log message via unescaped quote characters in request-derived fields

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-11-02 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [amit.GitGud](https://github.com/amitu314), [Ervin Hegedüs](https://github.com/airween)
- **Fixed by / Contributors:** [amit.GitGud](https://github.com/amitu314), [Guilherme Facini](https://github.com/7acini), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-9346-fcqm-h4vp](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9346-fcqm-h4vp)

**Summary:** libModSecurity v3 writes request-derived values into the error log message, the `[key "value"]` fields that the connector logs on every rule match, without escaping the `"` character. A client can put a `"` into the request URI, an argument name, or a matched value, close the field early, and add fields of its own. The forged fields look like real fields that ModSecurity produced, such as `[unique_id]` or the client address.

---

### GHSA-j87m-vm3f-93p4: @pm, @pmFromFile and @pmf miss listed phrases due to wrong Aho-Corasick fail links, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.17`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-11-17 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-j87m-vm3f-93p4](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-j87m-vm3f-93p4)

**Summary:** The Aho-Corasick matcher behind `@pm`, `@pmFromFile` and `@pmf` builds wrong fail links, so these operators report "no match" for some inputs that do contain a listed phrase, with no error and nothing in the logs. A remote, unauthenticated client can place a phrase directly after the beginning of another, overlapping phrase of the same (public) list and pass the rule. With `modsecurity.conf-recommended` and CRS v4.30.0 at paranoia level 1, `GET /?file=app/etc/env.php` passes rule 930120 and `GET /app/config/parameters.yml` passes rule 930130, while `x/etc/env.php` and `/config/parameters.yml` are blocked. Both ModSecurity v2 and libModSecurity v3 are affected. In v3 a second defect in the same matcher makes any phrase that contains the byte 0xFF never match where `char` is signed, and with some C libraries (such as musl) any phrase that contains a byte from 0x80 up.

## ModSecurity-nginx

All advisories in this section are fixed in **ModSecurity-nginx 1.0.5**: [release notes and downloads](https://github.com/owasp-modsecurity/ModSecurity-nginx/releases/tag/v1.0.5). We recommend upgrading the connector together with libmodsecurity3 3.0.18.

### GHSA-7748-q8qp-wp28: Connection and request leak in access handler when nginx rejects the request body (DoS)

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-12 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-7748-q8qp-wp28](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-7748-q8qp-wp28)

**Summary:** A remote, unauthenticated client can permanently take an nginx worker out of service with about 510 requests of roughly 150 bytes each, on any location with `modsecurity on`. Each request whose body nginx rejects while the ModSecurity access handler is waiting for it leaks the request, its connection and its `Transaction`. These stay allocated after the client disconnects, until the worker is reloaded or restarted, and none of these requests appears in the access or audit log. There is no memory corruption; this is a denial of service, and the rules play no part (it also happens with `DetectionOnly`, `SecRequestBodyAccess Off`, or no rules at all).

---

### GHSA-7hhv-x783-78j8: Phase 3 deny not enforced when the error page is not flushed at once; worker crash on fastcgi_pass

- **Severity:** MEDIUM (CVSS: 6.5)
- **Affected Versions:** `>= 1.0.2, <= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-14 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7hhv-x783-78j8](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-7hhv-x783-78j8)

**Summary:** A phase 3 `deny` or `redirect` in ModSecurity-nginx is not enforced when nginx cannot write the error page in a single call. A remote, unauthenticated client can then receive the full response body the rule withheld, appended after the 403 page, while `error.log` still records "Access denied … (phase 3)". On `fastcgi_pass` locations (for example PHP-FPM) the same request instead crashes the worker with a NULL pointer dereference, and this can be repeated at will. Source reading indicates `grpc_pass` crashes the same way, but that was not run. The precondition is a rule that is disruptive in phase 3 for a response the client can provoke. An operator's own phase 3 rule is enough. OWASP CRS v4.30.0 in its default setup has no such rule: it needs both paranoia level 2 and early blocking, plus a denied response whose `Content-Type` is not inspected in phase 4 (e.g. `application/json`).

---

### GHSA-h468-rphv-32xj: Stale waiting_more_body parks error_page redirects after a failed request body read (DoS)

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-13 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-h468-rphv-32xj](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-h468-rphv-32xj)

**Summary:** A remote client with no credentials can make an nginx server running ModSecurity-nginx stop answering. It needs `modsecurity on` plus a custom `error_page 400` or `413` (or `post_action`). The client sends a chunked POST whose body fails to parse or exceeds `client_max_body_size`, and the request is then parked with no response and no timer. If the client writes the bad chunk and closes in the same segment, the connection, request pool and ModSecurity transaction are never released. 520 such requests of about 90 bytes each left a worker with the default 512 `worker_connections` unable to serve a following `GET` until it was restarted. There is no memory corruption and nothing reaches the backend uninspected.

---

### GHSA-r356-2ww2-r69w: NULL r->request_body dereference in access handler with error_page 413 (worker crash)

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `<= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-13 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-r356-2ww2-r69w](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-r356-2ww2-r69w)

**Summary:** An unauthenticated HTTP/1.x client can crash an nginx worker running ModSecurity-nginx with a single request under 200 bytes: headers only, with a `Content-Length` above `client_max_body_size`. The worker dies with SIGSEGV, every connection it was serving is dropped, and the request can be repeated as fast as the master respawns workers. The crash is a read through a NULL `r->request_body` at `src/ngx_http_modsecurity_access.c:379`, with no memory corruption. It requires `modsecurity on` and an `error_page` for 413 whose target takes one more internal redirect (a `try_files … @app` or `try_files … /front.php` fallback, or a directory served through `index`), or `recursive_error_pages on`. In releases v1.0.2 to v1.0.4, a plain `error_page 413 /413.html;` is enough.

---

### GHSA-qhmw-95pf-vvf2: NULL method passed to msc_process_uri() aborts the worker on HTTP/2 without :method

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `<= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-14 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-qhmw-95pf-vvf2](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-qhmw-95pf-vvf2)

**Summary:** A remote, unauthenticated client can kill an nginx worker running ModSecurity-nginx with a single HTTP/2 HEADERS frame that carries `:path` but no `:method`. The client can repeat this as fast as the master restarts workers, and each time every connection on that worker is dropped. The server must have HTTP/2 enabled and `modsecurity` on where nginx sends the rejected request next: an `http`- or `server`-level `error_page 400` (or `494`) pointing at a named location that reaches the access phase, for example an `@error` location that proxies to an error-page service, or a `post_action` (to a URI or to a named location).

---

### GHSA-278m-3w2f-cc2q: WAF bypass for requests routed through error_page to a backend

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 1.0.1, <= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-14 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-278m-3w2f-cc2q](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-278m-3w2f-cc2q)

**Summary:** ModSecurity-nginx does not block requests that nginx routes through `error_page` to a proxied location. For those requests it evaluates phase 1, logs any deny, and then discards it; it never reads the body and never runs phase 2. Any remote client can use this wherever the configuration sends an error raised before the access phase to a location with a real content handler. The common `error_page 418 = @backend; return 418;` routing idiom is one example: every request to that location reaches the backend uninspected, even with `modsecurity.conf-recommended` and CRS v4.30.0 in blocking mode. What the attacker gains beyond reaching the backend depends on the backend.

---

### GHSA-3456-jqw9-4gr4: Internal redirect (try_files, index, X-Accel-Redirect) bypasses the target location's rules

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-14 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-3456-jqw9-4gr4](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-3456-jqw9-4gr4)

**Summary:** A remote client can get past ModSecurity rules defined in a specific location by sending its request to a URI that nginx internally redirects into that location (via `try_files`, `index` or `X-Accel-Redirect`). After such a redirect the request is judged only by the rules of the location nginx entered first, so a payload that gets a 403 when sent directly to the target location is proxied to the backend. This requires that both locations have `modsecurity on` and that the target location adds its own `modsecurity_rules*` or turns `SecRuleEngine On`. Rules defined at `http` or `server` level are still evaluated on both paths.

---

### GHSA-4p43-6vgc-x9j9: Response body inspection bypass for files sent with sendfile through an SSI include or behind auth_request

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-25 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-4p43-6vgc-x9j9](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-4p43-6vgc-x9j9)

**Summary:** With `sendfile on`, a remote client can get static files (and `proxy_cache` responses) that the operator's `RESPONSE_BODY` rules would block, as long as the content is pulled in by an SSI include or served from a location with `auth_request`. Phase 4 runs over an empty or shorter body, the client gets the file, and the audit log records the shorter body. The same file requested directly is inspected and denied.

---

### GHSA-92w2-mw7w-rqh4: Range requests choose which response bytes phase 4 inspects

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 1.0.4`
- **Timeline:** Advisory opened on 2026-12-08 | Published on 2026-12-14
- **Reported by:** [Tom Sommer](https://github.com/tomsommer)
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-92w2-mw7w-rqh4](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-92w2-mw7w-rqh4)

**Summary:** A remote, unauthenticated client can keep response-body (phase 4) rules from seeing the bytes they match by sending a `Range` header. nginx's range body filter runs before the connector's body filter, so the library gets only the requested range, or a multipart rearrangement of several ranges. The library is still told it is inspecting a full `200` response with its full `Content-Length`. A client can fetch the whole entity in pieces (one multi-range request, or several single-range requests) and no transaction ever contains a contiguous match. Nothing is blocked or logged.

---

### GHSA-mqhv-6cqv-jxp6: Content-encoded upstream responses are inspected as compressed bytes (phase 4 bypass)

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 1.0.4`
- **Timeline:** Advisory opened on 2026-12-08 | Published on 2026-12-14
- **Reported by:** [Tom Sommer](https://github.com/tomsommer)
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween)
- **GitHub Advisory:** [GHSA-mqhv-6cqv-jxp6](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-mqhv-6cqv-jxp6)

**Summary:** A remote, unauthenticated client decides whether phase 4 can read a response by sending `Accept-Encoding`. nginx forwards that header to the upstream by default. If the back end compresses its output (proxy, FastCGI or uwsgi), or the response comes from a `gzip_static` file or a cache entry stored compressed, the connector hands the compressed bytes to `msc_append_response_body()`. `RESPONSE_BODY` rules (CRS data-leak rules, custom patterns) then run on compressed data and do not match. Nothing is blocked or logged. Browsers send `Accept-Encoding` by default, so ordinary traffic is affected too, not only attackers.

---

### GHSA-jqxg-36p5-9cm3: Response body phase (phase 4) skipped when the upstream closes early or the client disconnects

- **Severity:** MEDIUM (CVSS: 4.8)
- **Affected Versions:** `<= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-14 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-jqxg-36p5-9cm3](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-jqxg-36p5-9cm3)

**Summary:** ModSecurity-nginx never runs the response body phase (phase 4) for a response that ends without a buffer carrying `last_buf`. The response is delivered to the client, no outbound rule is evaluated, and under the recommended `SecAuditEngine RelevantOnly` nothing reaches the error log or the audit log. There are two ways to trigger it:

---

### GHSA-x7j5-xv47-cxxw: Request body passes uninspected when its temporary file cannot be reopened

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 1.0.4`
- **Timeline:** OSS Scanner finding on 2026-10-26 | Advisory opened on 2026-11-25 | Published on 2026-12-14
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-x7j5-xv47-cxxw](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-x7j5-xv47-cxxw)

**Summary:** When nginx has spooled the request body to a temporary file, the access handler asks libModSecurity to open that file again by name and ignores the result. If the open fails, phase 2 runs over an empty body and the request is passed to the backend with its full body: nothing that depends on the body (`ARGS_POST`, `REQUEST_BODY`, `FILES`, JSON, XML) is evaluated, and no rule matches, so there is no audit record.

## Conclusion & Acknowledgments

We would like to thank everyone who reported these issues responsibly, wrote or tested fixes, and reviewed the changes in the private advisory forks. Please upgrade to mod_security2 2.9.16, libmodsecurity3 3.0.18 and ModSecurity-nginx 1.0.5.

I would also like to thank my employer, [Digitalwave](https://modsecurity.digitalwave.hu) [Hungary](https://www.digitalwave.hu/en/services/modsecurity) Kft., for supporting this work: most of my part in these releases was done during working hours.

Ervin Hegedüs
