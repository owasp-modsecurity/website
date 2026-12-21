---
title: 'Security Update Digest: Advisory Fixes in 2.9.17, 3.0.19 and nginx 1.0.6, 2026 December'
date: '2026-12-21T00:00:00+01:00'
author: airween
---

Today we released mod_security2 2.9.17, libmodsecurity3 3.0.19 and ModSecurity-nginx 1.0.6. Together they fix 71 security advisories: 57 in mod_security2, 53 in libmodsecurity3 (41 of them affect both engines) and 2 in the nginx connector.

<!--more-->

# Security Update Digest: Advisory Fixes in 2.9.17, 3.0.19 and nginx 1.0.6

One week after the December 14 releases, this is the second security release of the month. After 2.9.16 and 3.0.18 our maintainers went on with the findings of Anthropic's OSS Scanner that were still present in both engines, and fixed them together with the issues that community members reported in the same areas. For the scanner findings, the timeline shows the date of the scanner finding, the date we opened the advisory and the publication date. Thank you to everyone who reported an issue, wrote or tested a fix, or reviewed one.

Huge thanks to [Felipe Zipitría](https://github.com/fzipi) and [Tom Sommer](https://github.com/tomsommer): they reviewed almost every one of these fixes, many of them more than once, and without them these releases would not have been possible. Thanks also to [Hiroaki Nakamura](https://github.com/hnakamur) for his work on the multipart parser, and to everyone who helped with these releases in any way; unfortunately, there are too many of you to list here.

This digest lists each advisory only briefly: severity, affected versions, timeline, credits, the first paragraph of the advisory's summary and, where the fix changes behaviour, the "Behaviour change" note of the `CHANGES` file. Follow the advisory link for the full details, proof of concept and workarounds. No CVE IDs were requested for these advisories.

## Before you upgrade

Many of these fixes make the engines stricter, and some change what a variable holds, so rules and exclusions written for the old behaviour may need a look. The most visible changes:

- **Multipart request bodies** are checked more strictly. New conditions set `MULTIPART_STRICT_ERROR` (rule 200003 of `modsecurity.conf-recommended` rejects them with 400): a part with `filename*` but no `filename`, an unsupported `filename*` charset, a part that declares a nested multipart body, encoded-word field names, and several malformed `Content-Disposition` spellings. When a part has both `filename` and `filename*` with different values, both are inspected and `TX:MSC_MULTIPART_FILENAME_MISMATCH` makes rule 200005 deny the request; .NET clients that send an RFC 2047 encoded `filename` next to `filename*` need the exclusion described in `modsecurity.conf-recommended`.
- **`modsecurity.conf-recommended`** gets new rules: 200016 (a `filename=` / `filename*=` inside a quoted part name) and 200017 (a request target without a path). Behind ModSecurity-nginx, use rule 200017 with connector 1.0.6 or later.
- **XML request bodies** that the engines cannot inspect reliably are now a parse failure (`REQBODY_ERROR`, 400 from rule 200002): a DTD internal subset, a version other than 1.0, an ASCII-incompatible encoding, or a body libxml2 cannot decode.
- **Transformations** such as `t:base64Decode`, `t:base64DecodeExt`, `t:htmlEntityDecode`, `t:removeComments`, `t:cssDecode` and `t:sqlHexDecode` now handle input that they used to cut short, skip or decode differently from common backends, so rules can match values they missed before.
- **Logging:** a rule that matches more than 100 times in one transaction logs 100 messages and a summary.
- **ModSecurity-nginx 1.0.6:** a request that ModSecurity denied no longer reaches a backend through `error_page` to a named location or through `post_action`, which can replace custom error pages served from a named location.

Each advisory below repeats the "Behaviour change" note of its fix, and the `CHANGES` file of each release has the full list. Please read them before upgrading.

The advisories in each section are listed by CVSS score, highest first.

## mod_security2

All advisories in this section are fixed in **mod_security2 2.9.17**: [release notes and downloads](https://github.com/owasp-modsecurity/ModSecurity/releases/tag/v2.9.17). 41 of them also affect libmodsecurity3 and are listed in both sections.

### GHSA-2c7f-4p3h-5444: filename* precedence in libmodsecurity 3.0.17 exposes only the extended value to FILES-based rules, hiding PHP's filename= from inspection (PHP-facing inverse of CVE-2026-104269)

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `>= 2.9.15, <= 2.9.16`
- **Timeline:** Advisory opened on 2026-10-27 | Published on 2026-12-21
- **Reported by:** [t3lesph0re](https://github.com/t3lesph0re), [firmansyahgavine](https://github.com/firmansyahgavine)
- **Fixed by / Contributors:** [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Hiroaki Nakamura](https://github.com/hnakamur)
- **GitHub Advisory:** [GHSA-2c7f-4p3h-5444](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2c7f-4p3h-5444)

**Summary:** libmodsecurity 3.0.17 populates the FILES collection from the RFC 2231/5987 filename* parameter. When a multipart part contains both filename="blocked.php" and filename*=utf-8''safe.jpg, FILES-based rules (e.g. CRS 933110) inspect safe.jpg, while a PHP backend uses blocked.php for $_FILES['name']. A .php upload that 3.0.16 blocked is accepted by 3.0.17. This is the PHP-facing inverse of CVE-2026-104269 / GHSA-5pww-8rfg-9crf, whose fix moved precedence to filename* and whose advisory lists PHP as unaffected in the original direction.

**Behaviour change:** Both values are added to FILES and MULTIPART_FILENAME; when they differ, TX:MSC_MULTIPART_FILENAME_MISMATCH is set and rule 200005 of modsecurity.conf-recommended denies the request. .NET uploads (HttpClient) with a non-ASCII file name send an RFC 2047 encoded filename next to filename* and need the line SecRuleUpdateTargetById 200005 "!TX:MSC_MULTIPART_FILENAME_MISMATCH" after the Include of modsecurity.conf-recommended (see the comment there).

---

### GHSA-6vc5-6jv2-23c5: A multipart part with `filename*` but no `filename` is misclassified: libModSecurity v3 files it as an upload, so its value bypasses every ARGS rule; ModSecurity v2 keeps it out of FILES, so file-name rules do not see it

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `>= 2.9.15, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-11-27 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Kyle Wu](https://github.com/kylekkkk61)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6vc5-6jv2-23c5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6vc5-6jv2-23c5)

**Summary:** Since 3.0.17, a remote, unauthenticated client can keep the value of any `multipart/form-data` field out of `ARGS` and `ARGS_POST` by adding the RFC 2231 parameter `filename*` (and no `filename`) to the part's `Content-Disposition` header. libModSecurity files such a part as an upload and sets no error or strict flag, while backends that recognise only a parameter literally named `filename`, such as PHP and python-multipart 0.0.30 or later (and so Starlette), hand its body to the application as an ordinary form field. With `modsecurity.conf-recommended` and CRS 4.30.0 at paranoia level 1 or 2, SQL injection, XSS and command-injection payloads in such a field reach the application with no rule matched. The value also escapes `SecRequestBodyNoFilesLimit`. The regression was introduced in 3.0.17 by commit 463db0c840fa, part of the fix for CVE-2026-104269 / GHSA-5pww-8rfg-9crf; 3.0.16 rejected the same header. 3.0.18 is still affected.

**Behaviour change:** A part with filename* and no filename or an empty one (also with an empty filename*) sets MULTIPART_INVALID_PART and MULTIPART_STRICT_ERROR (400 from rule 200003); the part keeps its type: without filename it stays a form field (ARGS, ARGS_POST), with filename="" it stays a file.

---

### GHSA-f2wv-xwh6-49f2: Nested multipart/mixed file uploads bypass libmodsecurity FILES inspection

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** Advisory opened on 2026-09-18 | Published on 2026-12-21
- **Reported by:** [Moritz Theile](https://github.com/Moritz-cmd)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi), [Hiroaki Nakamura](https://github.com/hnakamur)
- **GitHub Advisory:** [GHSA-f2wv-xwh6-49f2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-f2wv-xwh6-49f2)

**Summary:** libmodsecurity v3.0.16 does not expose files contained in a nested `multipart/mixed` part through `FILES`. It exports the complete inner MIME container through `ARGS` instead.

**Behaviour change:** Every part, file or field, whose Content-Type declares a multipart media type sets MULTIPART_STRICT_ERROR (400 from rule 200003); this includes a saved web page (.mht, multipart/related).

---

### GHSA-64p4-v677-843q: multipart `filename*` value copied without a NUL terminator, out-of-bounds read lets a request crash the Apache child or change the inspected file name

- **Severity:** HIGH (CVSS: 8.2)
- **Affected Versions:** `>= 2.9.15, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-11-27 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [brakogh](https://github.com/brakogh), [Abraham](https://github.com/Hamibubu), [kuzushi](https://github.com/kuzushi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-64p4-v677-843q](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-64p4-v677-843q)

**Summary:** The multipart parser of ModSecurity v2 copies the value of the RFC 2231 `filename*` parameter without a NUL terminator and then reads it as a C string, so the read continues into the request pool until it reaches a zero byte. A single unauthenticated `multipart/form-data` request of about 12 KB can crash the Apache child that handles it, with `modsecurity.conf-recommended` as shipped (`DetectionOnly`) or with `SecRuleEngine On`. With a different request shape, stale pool bytes are appended to the file name that `FILES` and `MULTIPART_FILENAME` rules see (`a.php` becomes `a.php` plus 10 bytes), so an end-anchored file name rule misses the upload. The defect came with `filename*` support in commit c6bd53d2dd96 (2.9.15, the fix for CVE-2026-104269 / GHSA-5pww-8rfg-9crf). libModSecurity v3 is not affected.

---

### GHSA-2x73-pmqm-jpgv: XML request bodies: internal entity expansion is not counted against SecRequestBodyNoFilesLimit (CPU DoS)

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-2x73-pmqm-jpgv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2x73-pmqm-jpgv)

**Summary:** `SecRequestBodyNoFilesLimit` is applied to the raw bytes of an XML request body, but the rules that read `XML:/*` or `XML://@*` get the text with all entity references expanded, and neither engine measures it. A remote, unauthenticated client can POST a body of about 1.1 to 1.4 KB whose internal DTD entities expand to about 9 MB, roughly 70 times what the default limit (131072 bytes) admits, and every rule with an `XML:` target inspects that text, once per rule. With `modsecurity.conf-recommended` and OWASP CRS, one such request keeps a ModSecurity v2 worker at 100% CPU for far longer than any admitted body (the longest run was stopped after 25 minutes, still running) and costs libModSecurity v3 several seconds of CPU per request, minutes with filler text that some CRS regexes are already slow on. The request raises no alert. `SecXmlExternalEntity Off` (the CVE-2013-1915 fix) covers external entities only, not entities declared in the body. The only bound today is libxml2's own amplification limit.

**Behaviour change:** A body whose DOCTYPE has an internal subset (also an empty one) gets REQBODY_ERROR ("XML: DTD internal subset is not allowed."), denied with 400 by rule 200002; @validateDTD and @validateSchema on XML now match an XML body with a request body error.

---

### GHSA-5cpf-29xh-23wq: JSON keys containing a dot grow the argument prefix quadratically, exhausting memory and CPU

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.8.0, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-5cpf-29xh-23wq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-5cpf-29xh-23wq)

**Summary:** The ModSecurity v2 JSON body processor keeps the `ARGS` name prefix as one string, copies it into the request pool every time an object or array opens or closes, and finds the enclosing level again by cutting at the last `.`. When a client-supplied key contains a dot, the cut removes only part of what the open appended, so the prefix grows with every sibling container and a stale segment stays behind. Any client that can send `Content-Type: application/json` can therefore make an Apache worker allocate hundreds of megabytes to gigabytes and spend seconds to a minute of CPU with one small body (48 KB: 576 MB and 3.7 s; 120 KB: 3.3 GB and 65 s), within `SecRequestBodyNoFilesLimit`, `SecRequestBodyJsonDepthLimit` and `SecArgumentsLimit`, and the request is answered with 200. The same bug also files every member that follows a dotted key holding an object or array under a different name: in `{"x.y":{},"id":"1 OR 1=1"}` the second member becomes `ARGS:x.id`, so a rule or exclusion written for the exact name `ARGS:id` does not see it (rules over all of `ARGS`, such as the OWASP CRS, still inspect the value). `modsecurity.conf-recommended` (as shipped, or with the engine On and the OWASP CRS) is affected by the resource exhaustion.

**Behaviour change:** Members after a JSON object or array whose key contains a dot get the name that follows the structure ({"x.y":{},"id":1} gives ARGS:id, was ARGS:x.id); names for keys without a dot are unchanged.

---

### GHSA-7wg3-v37m-47p2: audit log part H takes quadratic time and GBs of memory for many alerts with a long Host or path

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7wg3-v37m-47p2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7wg3-v37m-47p2)

**Summary:** An unauthenticated client can make one Apache worker thread spend more than a minute of CPU and grow the process to about 2.7 GB with a single 128 KB request, within all limits of `modsecurity.conf-recommended` with OWASP CRS v4.31.0 at paranoia level 1. The audit log part H writers format every stored alert line again in the transaction pool; once those lines are longer than 8 KB, the cost grows with the square of the number of alerts. The client controls the line length through a long `Host` header or path, which ModSecurity copies into every alert line, and the number of alerts through a body that matches many rules. Blocking does not help, because the work happens after the response is sent; `DetectionOnly` costs the same.

---

### GHSA-872r-g866-gv4x: folded multipart part headers use memory quadratic in continuation lines, ~460 MB for a 131 KB request

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-872r-g866-gv4x](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-872r-g866-gv4x)

**Summary:** For every continuation line of a folded multipart part header, ModSecurity v2 copies the whole header value accumulated so far three times into the request pool, which is not freed until the request ends. A continuation line can be two bytes (` \n`), so a header continued N times costs about 3·N²/2 bytes. A remote, unauthenticated client can make an Apache worker allocate about 460 MB with one `multipart/form-data` POST of 131 KB to any URL, below the `SecRequestBodyNoFilesLimit` of `modsecurity.conf-recommended`. Folding sets `MULTIPART_STRICT_ERROR`, but rule 200003 denies the request only after the memory has been allocated; with the shipped `DetectionOnly` the request is answered normally. The memory is held while the client keeps the request open, so a modest number of parallel requests can exhaust the host's memory and affect every site on the server.

---

### GHSA-96jg-6hw7-88gr: JSON/XML ancestor-key amplification: a 131 KB request allocates hundreds of MiB in ARGS before phase-2 inspection

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** Advisory opened on 2026-10-17 | Published on 2026-12-21
- **Reported by:** [Moritz Theile](https://github.com/Moritz-cmd)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-96jg-6hw7-88gr](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-96jg-6hw7-88gr)

**Summary:** In libModSecurity 3.0.17, the JSON body processor expands a long parent key into every scalar `ARGS` key. A 131,004-byte JSON body below the configured 131,072-byte no-files body limit, and producing only 999 arguments below the configured 1,000-argument limit, increased resident memory by 379,256 KiB (~370 MiB) and took 10.1 seconds across `appendRequestBody()` and `processRequestBody()` in an uninstrumented local test. Both request-body error indicators remained zero. The cost is incurred while constructing `ARGS`, before phase-2 policy can inspect `ARGS_COMBINED_SIZE`.

**Behaviour change:** A JSON or XML (SecParseXmlIntoArgs On|OnlyArgs) body whose argument names and values take more than 64 KiB and more than 8 times the body size sets REQBODY_ERROR.

---

### GHSA-c443-868w-r7xf: a small XML request body with ATTLIST namespace defaults makes the worker allocate gigabytes

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-c443-868w-r7xf](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-c443-868w-r7xf)

**Summary:** A remote, unauthenticated client can make a ModSecurity v2 worker allocate about 5 GiB of memory and spend about 44 seconds of CPU with one 120 KB `text/xml` POST, within every configured body limit. The XML request body processor lets libxml2 act on `<!ATTLIST>` declarations in the body's own DOCTYPE: a namespace default declared there is copied onto every matching element, so K declarations and M empty elements become K×M namespace nodes, with CPU growing as M×K². The cost is paid while the body is read, before phase 2, in `DetectionOnly` as well as `On`, with or without the CRS; the request itself is answered 200. Under a memory cap the child process dies. `SecXmlExternalEntity` does not apply (no entity is used), the body is well formed so `REQBODY_ERROR` stays 0, and rule 200000 of `modsecurity.conf-recommended` selects the XML processor from the `Content-Type` alone, so the application does not need to accept XML.

**Behaviour change:** A body whose DOCTYPE has an internal subset (also an empty one) gets REQBODY_ERROR ("XML: DTD internal subset is not allowed."), denied with 400 by rule 200002; @validateDTD and @validateSchema on XML now match an XML body with a request body error.

---

### GHSA-gcgf-7qg8-hwjx: t:sqlHexDecode truncates the value at a decoded 0x00 and reads and writes past a trailing hex literal

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-gcgf-7qg8-hwjx](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-gcgf-7qg8-hwjx)

**Summary:** The ModSecurity v2 decoder behind `t:sqlHexDecode` treats the request value as a C string although it is given a length. A remote, unauthenticated client can put the printable SQL literal `0x00` in front of a payload: the literal decodes to a NUL byte and the transformation reports the length of the value up to that byte, so `id=0x00 UNION SELECT password FROM users` reaches the rule's operator as an empty string, while a database that accepts `0x` literals still runs the whole statement. When a value ends in a complete `0x…` literal, the same loop steps over the value's terminator and keeps reading, and rewriting, memory behind the value until it meets a zero byte. Under parallel load on the worker and event MPMs this has crashed Apache child processes. Both effects need a rule that applies `t:sqlHexDecode` to request data; neither `modsecurity.conf-recommended` nor the OWASP CRS contains one. `SecRuleEngine DetectionOnly` does not help, because the transformation still runs. libModSecurity v3 is not affected.

**Behaviour change:** An odd-length 0x literal is read with an implied leading 0 and 0x9 decodes to a tab; a NUL byte no longer ends the value.

---

### GHSA-m9rq-hfm2-6m49: alert metadata is expanded and escaped in full before it is cut to 512 bytes (memory DoS)

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-m9rq-hfm2-6m49](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-m9rq-hfm2-6m49)

**Summary:** For every alert, ModSecurity v2 expands the `logdata` macro in full, escapes it with `log_escape_hex()` (four bytes per input byte), copies the result twice and only then cuts it to 512 bytes; `msg` and `tag` are built the same way without the cut. All intermediates are allocated in the transaction pool and kept until the request ends. A single unauthenticated POST of about 127 KB, within `SecRequestBodyNoFilesLimit` and the default argument limit, makes a worker allocate about 3 GB under `modsecurity.conf-recommended` and OWASP CRS at paranoia level 1, in `On` and in `DetectionOnly`; one added 8000-byte `Cookie` header pushes it past 5 GB. On a worker with a memory limit the process aborts ("Memory allocation failed, aborting process"), which under a threaded MPM also drops the other connections it serves.

---

### GHSA-p5fg-5854-5gfr: ctl:ruleRemoveTarget*/ruleRemoveBy* add a duplicate exclusion per matching variable (quadratic DoS)

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-p5fg-5854-5gfr](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-p5fg-5854-5gfr)

**Summary:** A rule's non-disruptive actions run once for every variable the rule matches, and each run of `ctl:ruleRemoveTargetById`, `ctl:ruleRemoveTargetByTag` or `ctl:ruleRemoveTargetByMsg` adds another identical entry to the transaction's exclusion table without checking whether it is already there. A client that repeats the argument such an exclusion rule tests N times (up to `SecArgumentsLimit`, 1000 by default) creates N duplicate entries, and ModSecurity then walks the whole table, running a tag or message regex per entry, for each of the N variables of every later rule. A remote, unauthenticated client can make an Apache worker spend about three minutes of CPU and allocate 2.6 GB of memory with a single 16 KB form POST, which stays under every configured limit, is answered 200 and logs nothing. This requires the site to have one ordinary run-time exclusion rule whose own target can match more than once per request (for example `ARGS:action`, `ARGS`, `ARGS_NAMES` or cookies), alone or as the last rule of a chain. The `ctl:ruleRemoveById/ByTag/ByMsg` actions append duplicates the same way; their cost is linear, but `ruleRemoveByTag` still drives one 16 KB request to about 410 MB. Stock `modsecurity.conf-recommended` plus OWASP CRS contains no such rule. `SecRuleEngine DetectionOnly` behaves the same as `On`. This is the same pattern as CVE-2025-48866 (`sanitiseArg`), in a different action.

---

### GHSA-q9c9-2475-2qhx: SecParseXmlIntoArgs copies element text and path quadratically, up to 1.8 GB per 130 KB request

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 2.9.9, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-q9c9-2475-2qhx](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-q9c9-2475-2qhx)

**Summary:** With `SecParseXmlIntoArgs On` or `OnlyArgs`, the SAX callbacks that turn an XML request body into `ARGS` rebuild the current element's text and its dotted path by copying the whole string so far into a new block of the request pool on every libxml2 event. The pool keeps every copy until the request ends, and the client decides how many events there are: libxml2 reports one `characters()` event per entity or character reference and per CR LF, and one start and end event per tag. A remote, unauthenticated client can make an Apache child allocate 0.5 to 1.8 GB with one XML request of about 130 KB, below `SecRequestBodyNoFilesLimit`; `modsecurity.conf-recommended` plus the OWASP CRS answer it with 200. Servers that leave `SecParseXmlIntoArgs` at its default `Off` are not affected.

---

### GHSA-rhcj-369w-cjx7: MULTIPART_PART_HEADERS copies a long part name per part header line: small multipart requests cost hundreds of MB

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-rhcj-369w-cjx7](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-rhcj-369w-cjx7)

**Summary:** Both engines expose every header line of a multipart part in the `MULTIPART_PART_HEADERS` collection, keyed by the part's field name, and both build or store that name once per header line. The number of header lines in a part is limited only by the request body limits. A remote, unauthenticated client can therefore send one part with a field name of a few kilobytes and thousands of short, distinct header lines, and turn each six-byte line into kilobytes of memory. In ModSecurity v2 with `modsecurity.conf-recommended` and the default OWASP CRS v4.31.0 (paranoia level 1), a 76 KB request costs about 23 s of CPU and 440 MB of memory in one Apache worker, and a 126 KB request 85 to 106 s and about 700 MB, depending on the machine; the request parses without error and is answered 200. In libModSecurity v3 a 128 KiB request costs about 270 MB (466 MB with CRS) and about 1 s of CPU, and larger bodies cost proportionally more before they are rejected. `SecRuleEngine DetectionOnly` behaves the same, and the URL does not need to exist.

**Behaviour change:** The part name copies of MULTIPART_PART_HEADERS count against SecRequestBodyNoFilesLimit (a form field now counts its name twice); a request over the limit is rejected with 413, also under SecRuleEngine DetectionOnly; forms with long field names close to the limit may need a higher limit.

---

### GHSA-6wxm-vhjj-458r: FULL_REQUEST holds uninitialised heap in place of multipart, JSON, XML and unprocessed request bodies

- **Severity:** HIGH (CVSS: 7.2)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6wxm-vhjj-458r](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6wxm-vhjj-458r)

**Summary:** Rules on `FULL_REQUEST` never see `multipart/form-data`, JSON, XML or processor-less (for example `text/plain`) request bodies. In their place they are given uninitialised heap memory, which can hold an earlier request's body from another client's connection. Any client can therefore hide a payload from such a rule by choosing a non-urlencoded content type. The stale bytes are also matched, logged and acted on in the wrong transaction: an earlier client's password can end up in a later client's `logdata`, and an attacker's request carrying a deny rule's pattern can get other clients' harmless requests of the same size answered 403. Only rules that target `FULL_REQUEST` are affected; neither `modsecurity.conf-recommended` nor OWASP CRS has one.

**Behaviour change:** Rules on FULL_REQUEST see these bodies (up to the stored body size, bodies stored on disk included); a body stored on disk is then kept in memory until the end of the transaction, as URLENCODED bodies already are; FULL_REQUEST is no longer cached by SecCacheTransformations.

---

### GHSA-g2cc-j69w-g935: @verifyCC, @verifyCPF, @verifySSN, @verifySVNR rescan the value after each rejected candidate: quadratic CPU

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-g2cc-j69w-g935](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-g2cc-j69w-g935)

**Summary:** The `@verifyCC`, `@verifyCPF`, `@verifySSN` and (v3 only) `@verifySVNR` operators find candidates with a regular expression and check each one with a checksum. After a candidate fails the checksum, they search again from a position just after the start of the search or of that candidate, so the same far candidate, or nearly the whole rest of the value, is matched again for every byte. The CPU time therefore grows with the square of the length of the inspected value. In libModSecurity v3 this happens with any pattern: one 128 KB urlencoded POST within the limits of `modsecurity.conf-recommended` costs 50 to 107 s of CPU, is answered 200, and can be repeated in parallel. In ModSecurity v2 it happens with patterns that can match long runs, such as `\d{13,}`, `\d+` or `.*`: 11 to 16 s for a 128 KB parameter; bounded patterns such as `\d{13,16}` are not affected in v2. libModSecurity v3 built against the legacy PCRE library (`./configure --with-pcre`; the default build uses PCRE2) is also affected without any candidate: `@verifyCC` does not stop when the pattern finds nothing, so any long value, even one with no digits at all, costs quadratic time (11 s for a 128 KB value with `\d{13,16}`). In v3, `@verifyCPF`, `@verifySSN` and `@verifySVNR` also let `^`, `\A`, `\b` and lookbehinds match at every byte offset, so a negated validation rule accepts arbitrary bytes in front of a valid number. Only sites with a rule that applies these operators to request data are exposed; neither `modsecurity.conf-recommended` nor OWASP CRS uses them.

**Behaviour change:** A PCRE limit hit sets TX:MSC_PCRE_LIMITS_EXCEEDED / TX:MSC_PCRE_ERROR and is neither a match nor a mismatch, as in @rx, and the rule goes on with its next variable; with SecInterceptOnError On it no longer ends the phase; rules whose pattern has many capture groups can now match.

---

### GHSA-q89h-47fr-hq24: t:base64DecodeExt writes a NUL byte past the buffer of an empty value, crashing worker processes

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-17 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Rieee-delrey](https://github.com/Rieee-delrey), [Andy Pitcher](https://github.com/andypitcher), [Superbot Helper](https://github.com/superbot-helper), [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-q89h-47fr-hq24](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-q89h-47fr-hq24)

**Summary:** For an empty value, the ModSecurity v2 `t:base64DecodeExt` transformation writes its terminating NUL byte into a zero-length pool allocation. When that allocation is the end of a pool node, the byte lands on the first address after the node. A remote, unauthenticated client can choose the sizes and the number of request values so that this happens, and under the threaded MPMs (worker, event) the write hits a read-only or just-unmapped page and the Apache child process dies with SIGSEGV, together with all requests it was serving. This needs a site rule that applies `t:base64DecodeExt` to a collection the client can fill with many values (`ARGS`, cookies, request headers); neither `modsecurity.conf-recommended` nor the OWASP CRS contains one. `SecRuleEngine DetectionOnly` does not help, because the transformation still runs. libModSecurity v3 is not affected.

**Behaviour change:** For malformed input only, t:base64DecodeExt returns the decoded payload where it returned an empty or truncated value (stray '=', NUL byte); '-' and '_' keep their URL-safe meaning.

---

### GHSA-vf79-45vc-rm83: JSON audit log part K takes quadratic time in the number of matches while holding the audit log lock

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-vf79-45vc-rm83](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vf79-45vc-rm83)

**Summary:** With `SecAuditLogFormat JSON` and part K in `SecAuditLogParts`, an unauthenticated client can make the audit log writer spend about 11 seconds of extra CPU on one request of 129 KB, within the recommended body limits. The writer holds the server-wide serial audit log mutex for that time, so every other request that has to be audit logged waits. For each part K entry the writer decides whether the rule matched by searching the list of matches from the start; the list has one element per matching variable, so part K is quadratic in the number of matches. Both settings are non-default (`modsecurity.conf-recommended` uses the native format without K). Requests that are not logged are not affected, and no memory is corrupted.

---

### GHSA-28fm-c3cp-5cjf: Multipart: unquoted boundary with tspecials or apostrophes is read differently by backends, hiding form fields from rules

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-28fm-c3cp-5cjf](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-28fm-c3cp-5cjf)

**Summary:** Both engines accept an unquoted multipart `boundary=` value that contains RFC 2045 tspecials (`( ) , / : = ?`), a space or apostrophes, use the whole value as the boundary and raise no flag. Many backends end an unquoted parameter value at the first tspecial (PHP and Rack at a comma, by their source; Python's `email` package and Werkzeug at any tspecial) or drop apostrophes and single quotes (Python's RFC 2231 handling; parsers that unquote `'…'` as well as `"…"`). The WAF and the application then split the same body at different delimiters. A part delimited by the backend's shorter boundary and placed inside a file part is file content for ModSecurity and an ordinary form field for the application, so no `ARGS`, `ARGS_NAMES` or `FILES` rule inspects it. A remote, unauthenticated client chooses the boundary, so no special configuration is needed; the backend must split the boundary differently and the application must be vulnerable to the hidden payload. With `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1, SQL injection, XSS and command injection fields and a `shell.php` upload pass with status 200 and no rule match.

**Behaviour change:** An unquoted boundary with a character that needs quoting sets MULTIPART_INVALID_QUOTING (400 from rule 200003); generators that put '=', ':' or '/' in an unquoted boundary (e.g. JavaMail-style `----=_Part_...`) get 400 too.

---

### GHSA-3f8r-632r-7f7r: Multipart: the filename* charset is ignored, so file-name rules and the field/file decision disagree with the backend

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 2.9.15, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-3f8r-632r-7f7r](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-3f8r-632r-7f7r)

**Summary:** In a multipart part header, `filename*=charset'language'value` names the charset of the file name. ModSecurity v2 and libModSecurity v3 record the charset (`MULTIPART_FILENAME_CHARSET`) but never apply it: they percent-decode the value and use the bytes as the file name. A backend that decodes the value with the charset the client named gets a different name. A remote, unauthenticated client can use this in two ways: label a name such as `shell.jsp` in EBCDIC (`IBM037`), UTF-7 or ISO-2022-JP so that `FILES` / `MULTIPART_FILENAME` rules see bytes that do not match while the backend stores `shell.jsp`; or use a value that decodes to an empty name in its charset (`iso-2022-jp''%1B%28B`, `utf-16''%FF%FE`) so that the engines treat the part as an upload while the backend reads it as an ordinary form field, keeping its content away from every `ARGS` rule. No error or strict flag is set, so the recommended configuration's rules 200002 and 200003 do not fire.

**Behaviour change:** A filename* charset other than utf-8, iso-8859-1 or us-ascii, and bytes 0x80-0x9F under iso-8859-1 or 0x80 and above under us-ascii, set MULTIPART_STRICT_ERROR (400 from rule 200003).

---

### GHSA-4678-fgqf-c58f: SecParseXmlIntoArgs: XML attribute values and mixed-content text never reach ARGS, so with OnlyArgs they bypass every rule

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 2.9.9, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-4678-fgqf-c58f](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-4678-fgqf-c58f)

**Summary:** With `SecParseXmlIntoArgs On` or `OnlyArgs` (directive or `ctl:parseXmlIntoArgs`), an XML request body is turned into `ARGS` by a SAX handler that creates one argument per leaf element with that element's text. Attribute values are never read, and text inside an element that also has a child element is discarded. With `OnlyArgs` the document tree is not built, so `XML:/*` and `XML://@*` are empty and these values are in no parsed variable at all. Any client that can send an XML body can then put a payload in an attribute (`<user name="PAYLOAD">`) or next to an empty child (`<name>PAYLOAD<b/></name>`) and get it past every rule that reads `ARGS` or `XML`, including the CRS attack rules, with no `REQBODY_ERROR`. With `On`, the CRS still sees the values through `XML:/*` and `XML://@*`, but rules that target `ARGS` alone do not. The default (`Off`) is not affected.

**Behaviour change:** Attributes and namespace declarations become arguments (`<path>.@name`, `.@xmlns`, `.@xmlns:<prefix>`) and text next to child elements is added too, so such bodies produce more arguments, which count against SecArgumentsLimit; over the limit the request ends with 500, as for too many leaf elements.

---

### GHSA-4mh4-w2xj-wwww: XML request bodies: entities declared in the body's own DTD hide their content from XML rules

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-4mh4-w2xj-wwww](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-4mh4-w2xj-wwww)

**Summary:** The XML request body processor of ModSecurity v2 and libModSecurity v3 builds the document tree behind the `XML:` variable with libxml2's default options (no entity substitution, no DTD attribute defaults) and accepts it as soon as it is well formed. A remote, unauthenticated client can declare internal entities (and attribute-list defaults) in the body's own `DOCTYPE` so that the text and attributes the application reads are missing from, or split up in, what the `XML:/*` and `XML://@*` rules receive. With `modsecurity.conf-recommended` (`SecRuleEngine On`) and OWASP CRS at paranoia level 1, SQL injection, XSS, path traversal and command injection payloads that are denied when written out are passed with 200, `REQBODY_ERROR` at 0 and nothing logged. The payload reaches the application when its XML parser accepts a DOCTYPE and expands internal entities or applies attribute defaults, as Python's expat-based parsers do by default; parsers that refuse a DOCTYPE are not exposed. `SecXmlExternalEntity Off` does not help, because only entities declared inside the body are used.

**Behaviour change:** A body whose DOCTYPE has an internal subset (also an empty one) gets REQBODY_ERROR ("XML: DTD internal subset is not allowed."), denied with 400 by rule 200002; @validateDTD and @validateSchema on XML now match an XML body with a request body error.

---

### GHSA-6g2j-2436-v8x8: t:base64Decode truncates or skips Base64 with a stray byte, missing padding or a NUL, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Easton97-Jens](https://github.com/Easton97-Jens)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6g2j-2436-v8x8](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6g2j-2436-v8x8)

**Summary:** `t:base64Decode` hands the operator something other than what a lenient Base64 decoder in the application recovers when the encoded text is slightly malformed. ModSecurity v2 decodes only the part before the first byte outside the standard alphabet (a `.`, a space, a URL-safe `-` or `_`, a NUL) and returns that prefix as if it were the whole value. libModSecurity v3 since 3.0.15 leaves the value completely undecoded when the `=` padding is missing or there is one surplus character, and in every 3.x release it decodes only the part before the first NUL byte. A remote, unauthenticated client can therefore hide a Base64-wrapped payload from any rule that uses `t:base64Decode`, including OWASP CRS rules 934100, 934101 and 934160, while Python's `base64.b64decode()`, PHP's non-strict `base64_decode()` or Perl's `MIME::Base64` in the backend decode the full payload.

**Behaviour change:** T:base64Decode decodes the whole value and skips bytes outside the standard alphabet (including NUL, '-' and '_'); values that are not Base64 reach the operator decoded, use multiMatch to inspect both; t:base64DecodeExt is the URL-safe reading.

---

### GHSA-7fm7-grqq-f9x2: FULL_REQUEST and FULL_REQUEST_LENGTH leave out the request line, so the URI escapes rules and size limits written on them

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7fm7-grqq-f9x2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7fm7-grqq-f9x2)

**Summary:** `FULL_REQUEST` is documented as the request line, the request headers and the request body, and `FULL_REQUEST_LENGTH` as its length. libModSecurity v3 builds `FULL_REQUEST` from the headers and the body only, so a rule on `FULL_REQUEST` never sees anything sent in the method, the path or the query string, and `FULL_REQUEST_LENGTH` does not count them. ModSecurity v2 builds `FULL_REQUEST` correctly but computes `FULL_REQUEST_LENGTH` without the request line. A remote, unauthenticated client can therefore get a payload past a v3 rule written on `FULL_REQUEST` by putting it in the URL, and can get past a size limit written on `FULL_REQUEST_LENGTH` (both engines) by putting the bytes in the request line, up to what the web server accepts there (8190 bytes with httpd's default `LimitRequestLine`). Only deployments with their own rules on these variables are affected: neither `modsecurity.conf-recommended` nor the OWASP CRS uses them.

**Behaviour change:** FULL_REQUEST_LENGTH grows by the request line + 2 and loses 1 for every request; FULL_REQUEST no longer ends in a NUL byte (t:length, $ anchors); rules that compare them with fixed numbers need review.

---

### GHSA-7r28-pqff-qxvx: phases 3 and 4 never run for responses produced through an internal redirect (RewriteRule, ErrorDocument)

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7r28-pqff-qxvx](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7r28-pqff-qxvx)

**Summary:** ModSecurity v2 never runs phase 3 (response headers) or phase 4 (response body) for a response that Apache produces through an internal redirect. Any remote client can therefore receive pages that outbound rules would block, such as a database error page that the OWASP CRS data-leakage rules (RESPONSE-95x) stop when the same page is requested directly. The precondition is common server configuration that the client does not need to control: a per-directory `RewriteRule` to a local URL (the `.htaccess` front controller that WordPress, Drupal, Laravel and similar applications install), a local `ErrorDocument`, mod_actions' `Action`, or a CGI script answering with a local `Location` header. Phases 1, 2 and 5 still run, so request inspection is intact, and nothing in the logs marks the response as uninspected. Server-context rewrites, `FallbackResource`, `DirectoryIndex` and reverse-proxy setups are not affected.

**Behaviour change:** Responses of internal redirects (per-directory RewriteRule, local ErrorDocument, Action, CGI local redirect) are inspected in phases 3 and 4; when a phase 3 or 4 rule denies while httpd serves an ErrorDocument, httpd answers with the original status and its own error page.

---

### GHSA-82g5-vc3j-xfr5: XML bodies decoded in any declared encoding; ASCII-incompatible ones (KOI-7, ISO 646, EBCDIC) hide payloads

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-82g5-vc3j-xfr5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-82g5-vc3j-xfr5)

**Summary:** The XML request body processor creates its libxml2 parsers without an encoding and never looks at the `charset` of the `Content-Type` header, so the request body itself decides how its bytes are read. A remote, unauthenticated client can declare an encoding that is not ASCII-compatible, such as `encoding="KOI-7"`, `"LATIN-GREEK"` or `"ISO646-DE"`: digits and XML markup stay as they are, the document stays well-formed and `REQBODY_ERROR` stays 0, but the letters the rules see are Cyrillic or Greek, while an application that decodes the body as UTF-8 or by the HTTP charset reads the original ASCII attack. With `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1, `1 union select password from users` in an XML element is denied as `encoding="UTF-8"` and passes as `encoding="KOI-7"`. In libModSecurity v3 the opposite also happens for EBCDIC bodies: the whole body is converted with the EBCDIC table libxml2 guesses from the first four bytes, the code page named in the declaration is never applied, and characters such as `$` (IBM285) are read as something else, while a backend parser that honours the declaration reads them correctly. The bypass needs an application that is vulnerable to the payload and reads the body differently from the WAF; the available encoding names depend on the iconv/ICU converters installed with libxml2.

**Behaviour change:** An XML body in an ASCII-incompatible encoding (also Shift_JIS, Big5, GBK, GB18030, ISO-2022, UTF-7), or UTF-16 / UCS-4 without the matching byte order mark, gets REQBODY_ERROR ("XML: Unsupported character encoding."), denied with 400 by rule 200002.

---

### GHSA-925v-h679-9fj7: @inspectFile lets a request through when the approver times out, exits non-zero or cannot be waited for

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-925v-h679-9fj7](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-925v-h679-9fj7)

**Summary:** `@inspectFile` with an external approver, typically a virus-scanner wrapper on `FILES_TMPNAMES`, lets a request through when the approver does not deliver a usable verdict. In ModSecurity v2 an approver that produces no output within Apache's `Timeout` turns into a rule error: the rule is skipped, including for every remaining file of the request, so a client can put a slow-to-scan decoy in front of the real payload. In libModSecurity v3 since 3.0.16 the operator discards a reject verdict when the approver exits with a non-zero status, and discards every verdict when it cannot collect the approver's exit status, which happens in hosts that ignore SIGCHLD or reap children themselves (nginx workers install such a handler). In each case an upload the approver rejected, or never examined, passes the `deny` rule; v3 logs nothing, v2 logs only "Rule processing failed".

**Behaviour change:** An approver that gives no verdict (start failure, timeout, no output, Lua error) makes the rule match, so an approver outage blocks uploads under a deny rule; a negated !@inspectFile rule no longer fires in that case.

---

### GHSA-9rc3-6x6f-c8qw: XML body processor treats a body libxml2 cannot decode as well-formed and empty, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9rc3-6x6f-c8qw](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9rc3-6x6f-c8qw)

**Summary:** The XML request body processor ignores the return value of libxml2's `xmlParseChunk()` and decides whether the body parsed only from the parser's `wellFormed` flag. When libxml2 cannot convert the body from its encoding, for example a UTF-16 body containing an unpaired surrogate, it stops and returns an error but (at least in libxml2 2.9.14) leaves `wellFormed` at 1 and produces no document. ModSecurity then reports a successful parse of an empty document: `REQBODY_ERROR` stays 0, rule 200002 of `modsecurity.conf-recommended` does not fire, every `XML:/*` target is empty, and nothing is logged. A remote, unauthenticated client can get the contents of an XML or SOAP body past all rules, including OWASP CRS, when the application's XML parser tolerates the undecodable bytes (Python's expat-based `xml.etree`, libxml2's in-memory `xmlReadMemory()` for bytes after the root element).

**Behaviour change:** Such a body is a parse failure: REQBODY_ERROR (400 from rule 200002) when the error is found in an earlier input chunk, the existing 500 when it is found in the final parse.

---

### GHSA-fh6q-524m-g494: Multipart: a bare CR in a part header line is accepted, so a form field can be hidden from ARGS

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-fh6q-524m-g494](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-fh6q-524m-g494)

**Summary:** The multipart request body parser of both engines splits the body into lines at LF only and accepts a bare carriage return (0x0d not followed by LF) inside a part header line without an error or a strict-mode flag. Backends that end a header line at a bare CR, such as Python's `email` package (used by `cgi.FieldStorage`) and Werkzeug, then see different part headers than ModSecurity does. A remote, unauthenticated client can use this to deliver a form field to the application that ModSecurity files as an upload or reads as empty, so its value never reaches `ARGS` / `ARGS_POST`. `MULTIPART_STRICT_ERROR` and `REQBODY_ERROR` stay 0, so the strict-mode rules of `modsecurity.conf-recommended` (200002-200004) do not block the request either.

**Behaviour change:** A bare CR in a part header line (also a line ending in CR CR LF) sets MULTIPART_INVALID_PART and MULTIPART_STRICT_ERROR (400 from rule 200003).

---

### GHSA-g946-5f24-9jg5: XML body processor does not apply ATTLIST default attributes, so a DOCTYPE-declared value bypasses XML://@* rules

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-g946-5f24-9jg5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-g946-5f24-9jg5)

**Summary:** A remote, unauthenticated client can get an XML attribute value past every rule that inspects `XML://@*` by declaring it as an `<!ATTLIST>` default in the request body's own DOCTYPE and leaving it off the element. Both engines build the XML tree with a libxml2 push parser that does not apply attribute defaults, so the attribute is missing from the tree ModSecurity inspects, while a backend whose XML parser applies internal-subset defaults, as XML 1.0 section 5.1 requires, sees it. The body is well formed, `REQBODY_ERROR` stays 0, and nothing is logged. This works with `modsecurity.conf-recommended` and OWASP CRS at paranoia level 1. The same gap lets such attributes pass `@validateSchema` and `@validateDTD` in v3.

**Behaviour change:** A body whose DOCTYPE has an internal subset (also an empty one) gets REQBODY_ERROR ("XML: DTD internal subset is not allowed."), denied with 400 by rule 200002; @validateDTD and @validateSchema on XML now match an XML body with a request body error.

---

### GHSA-hjm5-7qww-m57w: SecParseXmlIntoArgs drops entity text from ARGS when DOCTYPE has an external id; OnlyArgs hides the payload

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 2.9.9, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-hjm5-7qww-m57w](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-hjm5-7qww-m57w)

**Summary:** With `SecParseXmlIntoArgs OnlyArgs` (set by the directive or by `ctl:parseXmlIntoArgs=OnlyArgs`), a remote, unauthenticated client can hide any text in an XML request body from every rule. The client puts the text in an internal entity and gives the DOCTYPE a `SYSTEM` or `PUBLIC` identifier: `<!DOCTYPE user SYSTEM "x" [<!ENTITY e "…">]><user><name>&e;</name></user>`. The parser that fills `ARGS` cannot resolve entities, libxml2 treats the unknown reference as a recoverable warning because the declaration could be in the external subset, and the argument is stored empty (or with only the text around the reference). `REQBODY_ERROR` stays 0 and nothing is logged, while a backend whose XML parser expands internal entities reads the full payload. Under `OnlyArgs` no other variable holds the text. With `SecParseXmlIntoArgs On` the text is still visible in `XML:/*`, so only rules that inspect `ARGS` alone miss it. The default `Off` is not affected.

**Behaviour change:** With SecParseXmlIntoArgs On|OnlyArgs, a body that uses a named entity from an external DTD (e.g. XHTML with &nbsp;) gets REQBODY_ERROR (400 from rule 200002).

---

### GHSA-mm72-hhwm-8428: Multipart: Content-Disposition filename written with a space after = or {, }, * unquoted turns a form field into an upload

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-mm72-hhwm-8428](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-mm72-hhwm-8428)

**Summary:** The multipart parsers of ModSecurity v2 and libModSecurity v3 accept a `filename` parameter in a part's `Content-Disposition` written in forms that other multipart parsers reject or read differently: a space or tab after the `=` (`filename= "x"`), and an unquoted value containing `{`, `}` or `*` (`filename={x}`, `filename=*`). The engine files such a part as an upload, so its content is never added to `ARGS` / `ARGS_POST`, and it raises no `MULTIPART_*` flag, so rules 200002 and 200003 of `modsecurity.conf-recommended` stay silent. A backend that ignores the malformed parameter, such as Werkzeug 2.3 and later (Flask) for the first two forms or Python's `email` package with a modern policy for `*`, hands the same content to the application as an ordinary form field. A remote, unauthenticated client can therefore send any form-field payload past every rule that inspects arguments, with `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1. The application must itself be vulnerable to the payload; backends that read these spellings as ModSecurity does are not affected.

**Behaviour change:** Whitespace around the `=` of `name` / `filename` / `filename*` is a Content-Disposition error; unquoted values with `{`, `}` or `*`, a trailing ';' or whitespace after name / filename, whitespace after an unquoted name before the next ';', and anything but "; " between the filename value and the next parameter set MULTIPART_INVALID_QUOTING; new rule 200016 in modsecurity.conf-recommended rejects `filename=` / `filename*=` inside a quoted part name; rule 200016 runs with the compiled-in PCRE match limit (1500), so without JIT a quoted part name over about 725 bytes (PCRE2) or about 290 bytes (legacy PCRE) hits the limit (rule 200005); for .NET uploads see the `filename` / `filename*` entry above.

---

### GHSA-qgf7-g997-9888: Backslash escapes in a multipart Content-Disposition name rename the field or turn it into a file, with no strict error

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-qgf7-g997-9888](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-qgf7-g997-9888)

**Summary:** When ModSecurity v2 and libModSecurity v3 parse a double-quoted `name` in a multipart `Content-Disposition` header, they unescape `\\` and `\"` and keep a backslash before any other character, without setting `MULTIPART_INVALID_QUOTING`, so `MULTIPART_STRICT_ERROR` and the recommended rule 200003 stay silent. Backends read these escapes differently. A remote, unauthenticated client can send `name="i\d"`: ModSecurity files the value as `ARGS:i\d`, while a parser that implements quoted-pair (for example Python's `email` package) delivers the field `id`, so rules that select the argument by name (`ARGS:id`, `&ARGS:admin`, `ARGS_NAMES` deny-lists) miss it; this passes the OWASP CRS v4 at paranoia level 1. With `name="user[name]\\"; filename="a.txt"` ModSecurity closes the name after the escaped backslash, sees a `filename` parameter and treats the part as an upload, which takes it out of every `ARGS` rule, while a parser that knows only `\"` as an escape keeps reading the name and sees an ordinary form field; CRS rule 920120 rejects this second form.

**Behaviour change:** A part name with a backslash sets MULTIPART_INVALID_QUOTING (400 from rule 200003).

---

### GHSA-qgrh-jpmm-4gjv: Multipart: an empty filename* next to a filename keeps a form field out of ARGS

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 2.9.15, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [t3lesph0re](https://github.com/t3lesph0re), [firmansyahgavine](https://github.com/firmansyahgavine), [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-qgrh-jpmm-4gjv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-qgrh-jpmm-4gjv)

**Summary:** A remote, unauthenticated client can keep the value of any `multipart/form-data` field away from every `ARGS`, `ARGS_POST` and `ARGS_NAMES` rule by adding `filename="x"; filename*=UTF-8''` to the part's `Content-Disposition` header. Both engines accept the empty `filename*` value without setting any error or strict flag, and type the part as an upload because of the plain `filename`, so its content never reaches `ARGS`. Backends that let `filename*` replace `filename` (RFC 6266 §4.3) and treat a part with an empty file name as a form field, such as Go's `mime/multipart` (`ReadForm()`) and the multipart parsing of Django and Tornado, hand the same content to the application as an ordinary field. With `modsecurity.conf-recommended` (`SecRuleEngine On`) and OWASP CRS at paranoia level 1, an SQL injection or XSS payload that is denied with 403 in a plain field is answered with 200 in such a part, and nothing is logged.

**Behaviour change:** Both values are added to FILES and MULTIPART_FILENAME; when they differ, TX:MSC_MULTIPART_FILENAME_MISMATCH is set and rule 200005 of modsecurity.conf-recommended denies the request. .NET uploads (HttpClient) with a non-ASCII file name send an RFC 2047 encoded filename next to filename* and need the line SecRuleUpdateTargetById 200005 "!TX:MSC_MULTIPART_FILENAME_MISMATCH" after the Include of modsecurity.conf-recommended (see the comment there).

---

### GHSA-rgrg-m6jp-jjcg: t:compressWhitespace (v2, v3) and t:cmdLine/utf8toUnicode/cssDecode (v3) report rewritten values as unchanged; multiMatch skips them

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-rgrg-m6jp-jjcg](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-rgrg-m6jp-jjcg)

**Summary:** With `multiMatch`, a rule runs its operator on the value before the transformations and after every transformation that changed it. Several transformations rewrite the value but report it as unchanged: `t:compressWhitespace` in both engines when a single tab, newline, carriage return, vertical tab, form feed (or, in v2, NBSP) is turned into a space, and in libModSecurity v3 since 3.0.13 also `t:cmdLine` (case-only changes and same-length rewrites), `t:utf8toUnicode` (a dropped lone lead byte or NUL) and `t:cssDecode` (a removed backslash before a non-hex character). The rule then never tests the rewritten value. A remote, unauthenticated client can get a payload past a site rule that combines one of these transformations with `multiMatch` and whose pattern depends on the normalised form, for example `union%09select` against `@contains union select`. Nothing is logged. The OWASP CRS v4.30.0 uses `multiMatch` in 8 rules, none with `compressWhitespace`; 930110 uses `t:cmdLine` last, but its pattern does not depend on case, so CRS detection is not affected.

**Behaviour change:** A multiMatch rule with t:compressWhitespace also tests the value after a single TAB, LF, CR, VT, FF or NBSP was rewritten, so it can match (and add its score) once more.

---

### GHSA-v36c-6mp3-f3p9: t:removeComments drops the rest of the value at the first -- or # instead of at the end of that line: rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-v36c-6mp3-f3p9](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-v36c-6mp3-f3p9)

**Summary:** `t:removeComments` treats a SQL `--` or shell `#` line comment as running to the end of the whole value: it drops every byte after the marker, including the following lines. SQL engines end such a comment at the newline and execute what follows. A remote, unauthenticated client can therefore hide a payload from every rule that applies `t:removeComments` by putting `--` (or `#`) and a newline in front of it; the operator sees only the text before the marker, while the application receives the full value. The OWASP CRS does not use this transformation, so the exposure is in site-specific rules and virtual patches that do.

**Behaviour change:** The text after the line feed is kept ("a -- x\nb" gives "a \nb", was "a ").

---

### GHSA-vfrh-2w66-6rp2: @inspectFile approver judges only part of the value (cut at NUL, or not run when over the argv size limit): rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Easton97-Jens](https://github.com/Easton97-Jens)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-vfrh-2w66-6rp2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vfrh-2w66-6rp2)

**Summary:** When `@inspectFile` hands request content (rather than a temporary file name) to its approver, the approver may judge only part of it. In ModSecurity v2 a Lua approver receives the value only up to its first NUL byte. In libModSecurity v3 an external approver receives the value as one process argument: it sees only the bytes before the first NUL, and a value of 131072 bytes or more (the Linux limit for one argument) makes the program fail to start, which the operator reports as "no match". A remote, unauthenticated client can therefore put one NUL byte in front of the content the approver would reject, or pad the value, and the request passes the rule without any log entry while the backend receives the full content. This needs a non-default rule that applies `@inspectFile` to request content; approvers on `FILES_TMPNAMES` receive a path the engine generates and are not affected.

**Behaviour change:** A Lua approver gets the whole value; with an external approver, a value with a NUL byte matches without running the approver; @inspectFile on FILES_TMPNAMES is not affected.

---

### GHSA-wwwj-74pc-mqg6: t:base64DecodeExt: incomplete fix for GHSA-4j47-8qcr-jf59, a stray '=' still empties the decoded value (and over-reads in v2)

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-11-10 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Rieee-delrey](https://github.com/Rieee-delrey), [Andy Pitcher](https://github.com/andypitcher), [Superbot Helper](https://github.com/superbot-helper)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-wwwj-74pc-mqg6](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-wwwj-74pc-mqg6)

**Summary:** `t:base64DecodeExt` still discards the entire decoded value when the input contains a single `=` after the first digit of a 4-digit group. This is the issue described in GHSA-4j47-8qcr-jf59. That advisory lists 2.9.15 and 3.0.17 as patched, but the change shipped in those releases (5583b835 in v2, 562b3521 in v3) only added `-` and `_` to the decoding table. The padding abort is unchanged in v2.9.15, v3.0.17 and on the current `v2/master` and `v3/master` branches, and the PoC of GHSA-4j47-8qcr-jf59 (`dzBzV==YWxlcnQoMSk=`) still decodes to an empty string.

**Behaviour change:** For malformed input only, t:base64DecodeExt returns the decoded payload where it returned an empty or truncated value (stray '=', NUL byte); '-' and '_' keep their URL-safe meaning.

---

### GHSA-6xv7-6fhc-jqxq: Lua m.setvar() does not store its value as given (cut at NUL; v2 also parses +/- and macros), bypassing rules

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `>= 2.5.13, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6xv7-6fhc-jqxq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6xv7-6fhc-jqxq)

**Summary:** The Lua API function `m.setvar(name, value)` does not store the value the script passes. Both engines read it as a C string, so the stored value ends at the first NUL byte, although `m.getvar()` gives scripts the full value and the `setvar` action stores NUL bytes correctly. ModSecurity v2 additionally hands the value to the `setvar` action's executor, which reads it as rule syntax: a leading `+` or `-` turns it into a counter change (the stored value becomes `0`), and every `%{...}` is macro-expanded (an unresolved macro becomes empty). When a site's Lua script decodes or unpacks request data and stores it for later rules, a remote, unauthenticated client decides what those rules see: `x\0<script>…` is stored as `x`, `-<script>…` as `0`, and `<!--%{--><script>…<!--}-->` as `<!---->`. The request is forwarded unchanged, so the application receives the full payload. The condition is a Lua-enabled build and a site script that stores request-derived data with `m.setvar()`; `modsecurity.conf-recommended` and the OWASP CRS do not use Lua.

**Behaviour change:** M.setvar() stores name and value literally, NUL bytes included; "+N" / "-N" relative changes, %{...} macros and "!" unset no longer apply; keep counters of persistent collections in a setvar:ip.x=+N action, a Lua read-modify-write there is not merged with concurrent requests.

---

### GHSA-h65g-m8gh-93gx: t:utf8toUnicode truncates the inspected value at a NUL byte (rule evasion), ModSecurity v2 2.9.9 to 2.9.16

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `>= 2.9.9, <= 2.9.16`
- **Timeline:** Advisory opened on 2026-10-13 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Felipe Zipitría](https://github.com/fzipi)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-h65g-m8gh-93gx](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-h65g-m8gh-93gx)

**Summary:** In ModSecurity v2 2.9.9 through 2.9.16 the `utf8toUnicode` transformation truncates the transformed value at the first NUL byte that is followed by an ASCII byte. Any rule whose transformation chain includes `t:utf8toUnicode` therefore only inspects the part of the value that precedes the NUL, so an attacker can hide a payload from those rules by placing `%00` in front of it. Versions up to 2.9.8 and libModSecurity v3 are not affected.

**Behaviour change:** A NUL byte becomes %u0000 and the rest of the value is inspected; on 32-bit builds a value above about 682 MiB makes t:utf8toUnicode fail (Rule processing failed) instead of overflowing the heap.

---

### GHSA-m5gx-rm2g-vhx4: Multipart field and file names written as RFC 2047 encoded-words are inspected encoded and raise no error flag

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-m5gx-rm2g-vhx4](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-m5gx-rm2g-vhx4)

**Summary:** A double-quoted multipart field name or file name written as an RFC 2047 encoded-word (`name="=?UTF-8?B?…?="` or `name="=?UTF-8?Q?id?="`) is handed to the rules as its literal encoded text, and no multipart error flag is raised, so `MULTIPART_STRICT_ERROR` and `REQBODY_ERROR` stay 0 and the recommended rules 200002 and 200003 do not fire. A backend that decodes encoded-words reads the decoded name. A remote, unauthenticated client can therefore send a field that the application receives as `id` but that rules on `ARGS:id` never inspect, or put a payload into a field name (`ARGS_NAMES`) that the OWASP CRS would block in clear. Decoding was shown for Python's `email` package with `policy.HTTP` or `policy.default`; other stacks were not tested. Field values are still inspected, under the encoded name.

**Behaviour change:** A quoted part name with an encoded-word sets MULTIPART_INVALID_QUOTING (400 from rule 200003); a site that excludes MULTIPART_INVALID_QUOTING also loses this check.

---

### GHSA-wmv5-gp2j-p998: a multiMatch rule stores and logs one message per match without a limit (memory and log amplification)

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-wmv5-gp2j-p998](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-wmv5-gp2j-p998)

**Summary:** A rule with `multiMatch` stores one rule message in the transaction and writes one error-log line for every match, and nothing limits how many matches one rule can produce: the client chooses that number. ModSecurity v2 has no limit either: it logs one message for every matching value of any rule, and with `multiMatch` for every matching transformation stage. With `modsecurity.conf-recommended` and the OWASP CRS v4.31.0 at paranoia level 1, one 130 KB XML request makes the worker grow by about 170 MB and write about 37 MB to the error log and 37 MB to the audit log; CRS rule 930110 alone logs 50,830 times. The request is still blocked with 403, and in `DetectionOnly` it is answered 200 with the same cost. The cost is linear in the request size, bounded by `SecRequestBodyNoFilesLimit`, and paid again by every concurrent request. There is no memory corruption.

**Behaviour change:** A rule that matches more than 100 times in one transaction logs 100 messages and a summary, also without multiMatch; anomaly scores and other actions are unchanged; audit log part K lists each matched rule once.

---

### GHSA-2292-qq94-gv8r: Multipart: unmatched-boundary search looks only at the first 4 KB of a line, hiding a mid-line boundary

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-2292-qq94-gv8r](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2292-qq94-gv8r)

**Summary:** The multipart parser flags `MULTIPART_UNMATCHED_BOUNDARY` when part data contains `--` followed by the boundary in the middle of a line, so that rule 200004 rejects a body a lenient backend would split differently. The search only looks at one 4096-byte parser buffer that begins a line. When a line is longer than the buffer, the rest of the line is not searched, and a boundary split across two buffers is not found either. A remote, unauthenticated client can put about 4 KB of filler in a file part followed by `--boundary` and a form part; ModSecurity keeps it all as file content, nothing is flagged, and a backend that accepts a boundary that does not start a line reads an ordinary form field that no `ARGS` rule has inspected. The backend must accept such a boundary, and the application must be vulnerable to the hidden payload.

**Behaviour change:** "--" + boundary inside a line (e.g. in an uploaded file) sets MULTIPART_INVALID_PART and MULTIPART_STRICT_ERROR; with a boundary of one or two characters this is more likely in ordinary text.

---

### GHSA-44j9-r678-m47c: Response body not inspected when the response Content-Type has whitespace before the ';'

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-44j9-r678-m47c](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-44j9-r678-m47c)

**Summary:** ModSecurity v2 and libModSecurity v3 take the media type of a response from its `Content-Type` header by cutting at the first `;`, without removing the whitespace in front of it. For `Content-Type: text/html ; charset=utf-8`, which RFC 9110 allows, the media type becomes `text/html ` with a trailing space, the lookup in `SecResponseBodyMimeType` fails, and the response body is not inspected, even though `text/html` is listed. Every `RESPONSE_BODY` rule is then off for that response, including the OWASP CRS outbound rules for SQL error, source code and web shell leakage (950-956). Nothing is logged except a debug line. A client gains something when the protected application or a backend writes its header this way and leaks what those rules would have blocked, or when the client can influence the response `Content-Type` itself (see Impact).

**Behaviour change:** A response whose media type has whitespace around it is inspected when its type is listed in SecResponseBodyMimeType.

---

### GHSA-5xf6-vj93-f8mr: Multipart: a second filename after an empty first one is not rejected as a duplicate, so a form field is filed as an upload

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `>= 2.9.15, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-5xf6-vj93-f8mr](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-5xf6-vj93-f8mr)

**Summary:** Since the fix for GHSA-5pww-8rfg-9crf, a multipart part whose `Content-Disposition` repeats the `filename` parameter is rejected as a duplicate (`MULTIPART_STRICT_ERROR`, rule 200002 / 200003). Both engines decide whether `filename` was already seen by testing whether the stored value is non-empty, so `filename=""; filename="a.pdf"` is not a duplicate: the second value replaces the first and the part is an upload named `a.pdf`, with no flag set. A backend that keeps the first of two equal parameters reads an empty file name and treats the part as an ordinary form field. A remote, unauthenticated client can therefore deliver a form-field value that no `ARGS` rule inspected, and that passes a site rule restricting upload names. The same test guards `filename*`. The application must itself be vulnerable to the payload, and its multipart parser must keep the first parameter and treat an empty file name as "no file"; Python's `email` package does.

**Behaviour change:** A Content-Disposition that repeats filename or filename* after an empty first value is a duplicate (REQBODY_ERROR, MULTIPART_STRICT_ERROR), as a repeated non-empty value already was.

---

### GHSA-7q3j-r64m-8gqp: Multipart: boundary test skips lines of 3 bytes or less, so a short delimiter line hides later parts from rules

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7q3j-r64m-8gqp](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7q3j-r64m-8gqp)

**Summary:** The multipart parser of both engines compares a line with the boundary, or flags it as an unmatched boundary, only when `strlen()` of the line is greater than 3. A delimiter line that measures 3 bytes or less is therefore stored as part data without any flag: `--` LF (the delimiter of an empty boundary), or `--a` NUL CRLF after a one-character boundary (`strlen()` stops at the NUL). A backend that reads such a line as a delimiter sees the parts after it as form fields, while ModSecurity files them as content of the current part. A remote, unauthenticated client chooses the boundary and the line, so no special configuration is needed; the backend must accept the short delimiter, and the application must be vulnerable to the hidden payload. With `modsecurity.conf-recommended` and the OWASP CRS, the hidden fields reach no `ARGS` or `FILES` rule and `REQBODY_ERROR`, `MULTIPART_STRICT_ERROR` and rule 200004 stay silent.

**Behaviour change:** A line of 3 bytes or less that starts with "--" in a part (e.g. a bare "--" line) sets MULTIPART_UNMATCHED_BOUNDARY (rule 200004), as longer "--" lines already did; "--a" followed by a NUL byte after a one-character boundary gets 400 from rule 200002.

---

### GHSA-8rq3-g9vg-2xpf: SecRuleEngine DetectionOnly rewrites body limit Reject into ProcessPartial, kept after SecRuleEngine On

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `>= 2.6.0, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-8rq3-g9vg-2xpf](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-8rq3-g9vg-2xpf)

**Summary:** When `SecRuleEngine DetectionOnly` is parsed before blocking is enabled, ModSecurity v2 replaces a configured `SecRequestBodyLimitAction Reject` (and `SecResponseBodyLimitAction Reject`) with `ProcessPartial` while it reads the configuration, and a later `SecRuleEngine On`, in the same or a child context, or `ctl:ruleEngine=On`, does not restore it. The common setup of including `modsecurity.conf-recommended` unchanged (line 7 `SecRuleEngine DetectionOnly`, line 59 `SecRequestBodyLimitAction Reject`) and then setting `SecRuleEngine On` therefore runs with `ProcessPartial`. A remote, unauthenticated client can then send a request body larger than `SecRequestBodyLimit` and have the part past the limit forwarded to the backend uninspected instead of being refused with 413; over-limit responses are delivered after partial inspection instead of being answered with 500. Nothing is logged at load time.

**Behaviour change:** A configured Reject holds after SecRuleEngine On or ctl:ruleEngine=On; a configuration that includes modsecurity.conf-recommended and then sets SecRuleEngine On now answers 413 to request bodies over SecRequestBodyLimit (13107200) instead of inspecting them partially; DetectionOnly alone behaves as before.

---

### GHSA-9cv2-877h-9hmm: JSON body processor accepts an unterminated string after the top-level value without REQBODY_ERROR; tail uninspected

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9cv2-877h-9hmm](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9cv2-877h-9hmm)

**Summary:** The JSON request body processor accepts a body made of one complete JSON value followed by a double quote that is never closed, such as `{}"&q=<script>…`. Everything after the quote is left unparsed and creates no argument, yet `REQBODY_ERROR` is 0, so neither the argument rules nor the parse-error rule of `modsecurity.conf-recommended` (200002) fire. Other trailing data (`{}x…`, `{}"…"`) is correctly rejected. Any unauthenticated client can send such a body; it matters where the backend reads the raw body as something other than JSON, for example a form parser on a path where the JSON processor is forced, or a deployment that allows only `application/json` bodies.

**Behaviour change:** Such a body is refused with 500 before phase 2, as a JSON body that ends early (#2807), also with SecRuleEngine DetectionOnly.

---

### GHSA-9mcv-6mfg-5rh7: Multipart: the filename* language is not checked, so quotes or parameters in it split the header differently

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `>= 2.9.15, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9mcv-6mfg-5rh7](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9mcv-6mfg-5rh7)

**Summary:** The multipart parser of ModSecurity v2 and libModSecurity v3 validates the charset and the value of `filename*=charset'language'value` character by character, but accepts any byte except `'` as the language, including `"`, `\`, `;`, `=` and blanks. A remote, unauthenticated client can therefore put a lone double quote, or complete header parameters such as `; filename="shell.php"; x=`, into the language. ModSecurity then splits the `Content-Disposition` header differently from backends that treat `'` as an ordinary character and `"` as a quote: it can see a file upload where the backend sees a form field (so the field's content never reaches `ARGS`), or file the upload under a harmless name while the backend uses a hidden `filename="shell.php"`. No error or strict flag is set.

**Behaviour change:** A filename* language with any byte other than an ASCII letter, digit or '-' is a Content-Disposition error (-17) and sets MULTIPART_INVALID_QUOTING.

---

### GHSA-g6w5-g5v7-94m5: Cookie parsers drop a cookie with an empty name together with its value, so REQUEST_COOKIES rules never see it

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-g6w5-g5v7-94m5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-g6w5-g5v7-94m5)

**Summary:** The cookie parsers of ModSecurity v2 and libModSecurity v3 discard a cookie piece whose name is empty, together with its value. The value reaches neither `REQUEST_COOKIES` nor `REQUEST_COOKIES_NAMES`, no error variable is set, and nothing is logged. A remote, unauthenticated client can therefore put XSS, SQL injection or other payloads into such a piece and get them past every rule that inspects the cookie collections, with `modsecurity.conf-recommended` and OWASP CRS at paranoia level 1. The backend still sees the payload if it reads the raw `Cookie` header or uses a cookie parser that keeps it: Django's `parse_cookie()` returns it as the cookie named `""`, and Python's `http.cookies` reads it as part of the preceding cookie when ModSecurity v2 cut the header where Python does not. CRS removes `REQUEST_HEADERS:Cookie` from most of its header targets because the cookie collections are meant to cover it; only a few rules that read the raw header (for example 930100, 932170, 933170) still see the payload.

**Behaviour change:** REQUEST_COOKIES and REQUEST_COOKIES_NAMES can hold an entry with an empty name.

---

### GHSA-r2fc-q8vq-3p5r: t:cssDecode treats only LF as a CSS newline; CR, CRLF and FF split keywords such as url( and @import

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Nathan](https://github.com/nexrin)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-r2fc-q8vq-3p5r](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-r2fc-q8vq-3p5r)

**Summary:** `t:cssDecode` recognises only LF as a CSS newline. CSS has four: LF, CRLF (one unit), CR and FF. After a hex escape the decoder skips exactly one whitespace byte, so a CRLF loses only its CR: `@\69<CR><LF>mport` decodes to `@i<LF>mport`, while a browser reads `@import`. After a bare backslash it treats only LF as a line continuation, so `\<CR>`, `\<CR><LF>` and `\<FF>` keep the newline bytes in the value. A remote, unauthenticated client can therefore send a CSS keyword such as `url(` or `@import` that a rule applying `t:cssDecode` sees split by a newline byte, while the browser that receives the same bytes in a style sheet or `style` attribute reads it intact. The request passes the rule with no match and no error flag. This matters for sites with their own rule that applies `t:cssDecode` without `t:jsDecode` before it, in front of an application that places request data in a CSS context; the OWASP CRS is not affected, because all its `t:cssDecode` rules run `t:jsDecode` first.

---

### GHSA-rc8j-45h6-f49q: t:sqlHexDecode pairs the digits of an odd-length 0x literal from the left, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-rc8j-45h6-f49q](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-rc8j-45h6-f49q)

**Summary:** `t:sqlHexDecode` decodes SQL `0x…` hexadecimal literals by pairing their digits from the left. MySQL, MariaDB and SQL Server read a literal with an odd number of digits as if it had an extra leading `0` (`0xaaa` is `0x0aaa`). A remote, unauthenticated client can therefore write a hex-encoded payload with one digit fewer (or one more) than the even spelling: the database reads the intended string, preceded by one byte from 0x00 to 0x0f such as a tab or a newline, while the rule sees nibble-shifted bytes in which no part of the payload survives. A one-digit literal such as `0x9` is not decoded at all. This affects only rules that apply `t:sqlHexDecode`; neither `modsecurity.conf-recommended` nor the OWASP CRS uses it. The application must itself be open to SQL injection on such a database.

**Behaviour change:** An odd-length 0x literal is read with an implied leading 0 and 0x9 decodes to a tab; a NUL byte no longer ends the value.

---

### GHSA-x7fw-2fmw-2rgh: XML request bodies declared as version 1.1 are parsed by XML 1.0 rules, so U+0085 / U+2028 line ends hide white space from rules

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-x7fw-2fmw-2rgh](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-x7fw-2fmw-2rgh)

**Summary:** The XML request body processors of ModSecurity v2 and libModSecurity v3 accept a document that declares `version="1.1"`, but libxml2 implements only XML 1.0: it prints a warning ("Unsupported version '1.1'") and parses the document by the 1.0 rules. XML 1.1 makes U+0085 (NEL) and U+2028 line ends that the parser turns into a line feed (and into a space inside attribute values); XML 1.0 treats them as ordinary characters. So the rules inspect `XML:/*` and `XML://@*` with the raw `C2 85` bytes where an XML 1.1 parser gives the application white space. Neither CRS's `\s` nor `@detectSQLi` treats those bytes as white space. `REQBODY_ERROR` stays 0, so rule 200002 does not fire. A remote, unauthenticated client can therefore get SQL-injection and command-injection payloads that depend on white space past `modsecurity.conf-recommended` with the OWASP CRS at paranoia level 1, against a backend that parses the body with an XML 1.1 processor (Apache Xerces, the JDK's built-in parser). Backends built on libxml2 or expat read the body as ModSecurity does and are not affected.

**Behaviour change:** An XML body declared with a version other than 1.0 gets REQBODY_ERROR.

---

### GHSA-xxww-r6jm-qh9p: t:htmlEntityDecode does not decode semicolon-less &lt, &gt, &quot, &amp before a letter or digit, allowing XSS rule bypass

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-xxww-r6jm-qh9p](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-xxww-r6jm-qh9p)

**Summary:** `t:htmlEntityDecode` decodes `&lt;img` and `&lt img` to `<img`, but leaves `&ltimg` unchanged. The HTML standard lists `amp`, `gt`, `lt`, `nbsp`, `quot` and `shy` also without the semicolon, and its tokenizer takes the longest listed name, so a standard decoder (Python's `html.unescape()`, `html.parser`) turns `&ltimg` into `<img`. A remote, unauthenticated client can therefore hide `<`, `>`, `"` and `&` from every rule that relies on `t:htmlEntityDecode` by writing these references without the semicolon directly before a letter or digit, which is the case for the `<` of every opening tag. With `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1, `&ltimg src=&quotx&quotonerror=&quotalert(1)&quot&gt` passes with no rule matching, while the same markup with semicolons is denied. The precondition is an application that entity-decodes the value with such a decoder and uses the result as markup; a browser alone does not render the semicolon-less form as a tag.

**Behaviour change:** &amp, &gt, &lt, &nbsp, &quot and &shy are decoded by longest prefix (&ltimg gives <img, &lte=1 gives <e=1).

---

### GHSA-8xhq-p394-q6fp: Lua m.getvar() returns no value instead of nil for an absent variable, so Lua rules can fail open

- **Severity:** LOW (CVSS: 3.7)
- **Affected Versions:** `<= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-8xhq-p394-q6fp](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-8xhq-p394-q6fp)

**Summary:** In builds with Lua, `m.getvar()` pushes `nil` but tells Lua it returned zero values when the requested variable is absent (v2: also when its name cannot be resolved; v3: when the value is empty). Assigning the result to a local hides this, but when the call is passed directly as the last argument of `tostring()`, `tonumber()`, `type()` or `string.format("%s", …)`, the script fails with "bad argument … (value expected)". A failed `SecRuleScript` or Lua `@inspectFile` script counts as "no match", so its `deny` does not run, and every check later in the same script is skipped. A remote client triggers this by leaving out (or, on v3, emptying) the header, argument or cookie the script reads. Only custom Lua rules of this shape are affected; neither `modsecurity.conf-recommended` nor the OWASP CRS ships Lua rules.

---

### GHSA-xwvh-5rj8-3772: REQUEST_BODY_LENGTH and FULL_REQUEST_LENGTH stop at SecRequestBodyInMemoryLimit

- **Severity:** LOW (CVSS: 3.7)
- **Affected Versions:** `>= 2.6.0, <= 2.9.16`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-xwvh-5rj8-3772](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-xwvh-5rj8-3772)

**Summary:** ModSecurity v2 stops counting request body bytes once the body is moved from memory to the temporary file, so `REQUEST_BODY_LENGTH` and `FULL_REQUEST_LENGTH` never exceed roughly `SecRequestBodyInMemoryLimit` (131072 bytes by default and in `modsecurity.conf-recommended`). Where an operator relies on a rule such as `SecRule REQUEST_BODY_LENGTH "@gt 1048576" ... deny`, a remote, unauthenticated client can send a larger multipart upload (and, depending on the configuration, a `text/plain`, `application/octet-stream`, JSON or XML body) that the rule does not stop. `SecRequestBodyLimit` is not affected.

**Behaviour change:** For request bodies stored on disk both report the full stored body, so size rules on them start to match such bodies; a JSON body stored on disk that is malformed at its end gets the same JSON parser error as the same body in memory.

## libmodsecurity3

All advisories in this section are fixed in **libmodsecurity3 3.0.19**: [release notes and downloads](https://github.com/owasp-modsecurity/ModSecurity/releases/tag/v3.0.19).

### GHSA-2c7f-4p3h-5444: filename* precedence in libmodsecurity 3.0.17 exposes only the extended value to FILES-based rules, hiding PHP's filename= from inspection (PHP-facing inverse of CVE-2026-104269)

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `>= 3.0.17, <= 3.0.18`
- **Timeline:** Advisory opened on 2026-10-27 | Published on 2026-12-21
- **Reported by:** [t3lesph0re](https://github.com/t3lesph0re), [firmansyahgavine](https://github.com/firmansyahgavine)
- **Fixed by / Contributors:** [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Hiroaki Nakamura](https://github.com/hnakamur)
- **GitHub Advisory:** [GHSA-2c7f-4p3h-5444](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2c7f-4p3h-5444)

**Summary:** libmodsecurity 3.0.17 populates the FILES collection from the RFC 2231/5987 filename* parameter. When a multipart part contains both filename="blocked.php" and filename*=utf-8''safe.jpg, FILES-based rules (e.g. CRS 933110) inspect safe.jpg, while a PHP backend uses blocked.php for $_FILES['name']. A .php upload that 3.0.16 blocked is accepted by 3.0.17. This is the PHP-facing inverse of CVE-2026-104269 / GHSA-5pww-8rfg-9crf, whose fix moved precedence to filename* and whose advisory lists PHP as unaffected in the original direction.

**Behaviour change:** Both values are added to FILES and MULTIPART_FILENAME; when they differ, TX:MSC_MULTIPART_FILENAME_MISMATCH is set and rule 200005 of modsecurity.conf-recommended denies the request. .NET uploads (HttpClient) with a non-ASCII file name send an RFC 2047 encoded filename next to filename* and need the line SecRuleUpdateTargetById 200005 "!TX:MSC_MULTIPART_FILENAME_MISMATCH" after the Include of modsecurity.conf-recommended (see the comment there).

---

### GHSA-6vc5-6jv2-23c5: A multipart part with `filename*` but no `filename` is misclassified: libModSecurity v3 files it as an upload, so its value bypasses every ARGS rule; ModSecurity v2 keeps it out of FILES, so file-name rules do not see it

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `>= 3.0.17, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-11-27 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Kyle Wu](https://github.com/kylekkkk61)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6vc5-6jv2-23c5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6vc5-6jv2-23c5)

**Summary:** Since 3.0.17, a remote, unauthenticated client can keep the value of any `multipart/form-data` field out of `ARGS` and `ARGS_POST` by adding the RFC 2231 parameter `filename*` (and no `filename`) to the part's `Content-Disposition` header. libModSecurity files such a part as an upload and sets no error or strict flag, while backends that recognise only a parameter literally named `filename`, such as PHP and python-multipart 0.0.30 or later (and so Starlette), hand its body to the application as an ordinary form field. With `modsecurity.conf-recommended` and CRS 4.30.0 at paranoia level 1 or 2, SQL injection, XSS and command-injection payloads in such a field reach the application with no rule matched. The value also escapes `SecRequestBodyNoFilesLimit`. The regression was introduced in 3.0.17 by commit 463db0c840fa, part of the fix for CVE-2026-104269 / GHSA-5pww-8rfg-9crf; 3.0.16 rejected the same header. 3.0.18 is still affected.

**Behaviour change:** Such a part (also one with an empty filename or filename*) sets MULTIPART_INVALID_PART and MULTIPART_STRICT_ERROR (400 from rule 200003), and without that rule it is a form field (ARGS, ARGS_POST), not a file.

---

### GHSA-f2wv-xwh6-49f2: Nested multipart/mixed file uploads bypass libmodsecurity FILES inspection

- **Severity:** HIGH (CVSS: 8.6)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** Advisory opened on 2026-09-18 | Published on 2026-12-21
- **Reported by:** [Moritz Theile](https://github.com/Moritz-cmd)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi), [Hiroaki Nakamura](https://github.com/hnakamur)
- **GitHub Advisory:** [GHSA-f2wv-xwh6-49f2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-f2wv-xwh6-49f2)

**Summary:** libmodsecurity v3.0.16 does not expose files contained in a nested `multipart/mixed` part through `FILES`. It exports the complete inner MIME container through `ARGS` instead.

**Behaviour change:** Every part, file or field, whose Content-Type declares a multipart media type sets MULTIPART_STRICT_ERROR (400 from rule 200003); this includes a saved web page (.mht, multipart/related).

---

### GHSA-2x73-pmqm-jpgv: XML request bodies: internal entity expansion is not counted against SecRequestBodyNoFilesLimit (CPU DoS)

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-2x73-pmqm-jpgv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2x73-pmqm-jpgv)

**Summary:** `SecRequestBodyNoFilesLimit` is applied to the raw bytes of an XML request body, but the rules that read `XML:/*` or `XML://@*` get the text with all entity references expanded, and neither engine measures it. A remote, unauthenticated client can POST a body of about 1.1 to 1.4 KB whose internal DTD entities expand to about 9 MB, roughly 70 times what the default limit (131072 bytes) admits, and every rule with an `XML:` target inspects that text, once per rule. With `modsecurity.conf-recommended` and OWASP CRS, one such request keeps a ModSecurity v2 worker at 100% CPU for far longer than any admitted body (the longest run was stopped after 25 minutes, still running) and costs libModSecurity v3 several seconds of CPU per request, minutes with filler text that some CRS regexes are already slow on. The request raises no alert. `SecXmlExternalEntity Off` (the CVE-2013-1915 fix) covers external entities only, not entities declared in the body. The only bound today is libxml2's own amplification limit.

**Behaviour change:** A body whose DOCTYPE has an internal subset (also an empty one) gets REQBODY_ERROR ("XML: DTD internal subset is not allowed."), denied with 400 by rule 200002.

---

### GHSA-96jg-6hw7-88gr: JSON/XML ancestor-key amplification: a 131 KB request allocates hundreds of MiB in ARGS before phase-2 inspection

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `>= 3.0.0, <= 3.0.18`
- **Timeline:** Advisory opened on 2026-10-17 | Published on 2026-12-21
- **Reported by:** [Moritz Theile](https://github.com/Moritz-cmd)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-96jg-6hw7-88gr](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-96jg-6hw7-88gr)

**Summary:** In libModSecurity 3.0.17, the JSON body processor expands a long parent key into every scalar `ARGS` key. A 131,004-byte JSON body below the configured 131,072-byte no-files body limit, and producing only 999 arguments below the configured 1,000-argument limit, increased resident memory by 379,256 KiB (~370 MiB) and took 10.1 seconds across `appendRequestBody()` and `processRequestBody()` in an uninstrumented local test. Both request-body error indicators remained zero. The cost is incurred while constructing `ARGS`, before phase-2 policy can inspect `ARGS_COMBINED_SIZE`.

**Behaviour change:** A JSON or XML (SecParseXmlIntoArgs On|OnlyArgs) body whose argument names and values take more than 64 KiB and more than 8 times the body size sets REQBODY_ERROR.

---

### GHSA-rhcj-369w-cjx7: MULTIPART_PART_HEADERS copies a long part name per part header line: small multipart requests cost hundreds of MB

- **Severity:** HIGH (CVSS: 7.5)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-rhcj-369w-cjx7](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-rhcj-369w-cjx7)

**Summary:** Both engines expose every header line of a multipart part in the `MULTIPART_PART_HEADERS` collection, keyed by the part's field name, and both build or store that name once per header line. The number of header lines in a part is limited only by the request body limits. A remote, unauthenticated client can therefore send one part with a field name of a few kilobytes and thousands of short, distinct header lines, and turn each six-byte line into kilobytes of memory. In ModSecurity v2 with `modsecurity.conf-recommended` and the default OWASP CRS v4.31.0 (paranoia level 1), a 76 KB request costs about 23 s of CPU and 440 MB of memory in one Apache worker, and a 126 KB request 85 to 106 s and about 700 MB, depending on the machine; the request parses without error and is answered 200. In libModSecurity v3 a 128 KiB request costs about 270 MB (466 MB with CRS) and about 1 s of CPU, and larger bodies cost proportionally more before they are rejected. `SecRuleEngine DetectionOnly` behaves the same, and the URL does not need to exist.

**Behaviour change:** The part name copies of MULTIPART_PART_HEADERS count against SecRequestBodyNoFilesLimit (a form field now counts its name twice); over the limit no further entries are stored and REQBODY_ERROR is set (400 from rule 200002). When SecRequestBodyNoFilesLimit is not set, the name copies alone are bounded by 1 MiB; modsecurity.conf-recommended (131072) is not affected by that default.

---

### GHSA-g2cc-j69w-g935: @verifyCC, @verifyCPF, @verifySSN, @verifySVNR rescan the value after each rejected candidate: quadratic CPU

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-g2cc-j69w-g935](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-g2cc-j69w-g935)

**Summary:** The `@verifyCC`, `@verifyCPF`, `@verifySSN` and (v3 only) `@verifySVNR` operators find candidates with a regular expression and check each one with a checksum. After a candidate fails the checksum, they search again from a position just after the start of the search or of that candidate, so the same far candidate, or nearly the whole rest of the value, is matched again for every byte. The CPU time therefore grows with the square of the length of the inspected value. In libModSecurity v3 this happens with any pattern: one 128 KB urlencoded POST within the limits of `modsecurity.conf-recommended` costs 50 to 107 s of CPU, is answered 200, and can be repeated in parallel. In ModSecurity v2 it happens with patterns that can match long runs, such as `\d{13,}`, `\d+` or `.*`: 11 to 16 s for a 128 KB parameter; bounded patterns such as `\d{13,16}` are not affected in v2. libModSecurity v3 built against the legacy PCRE library (`./configure --with-pcre`; the default build uses PCRE2) is also affected without any candidate: `@verifyCC` does not stop when the pattern finds nothing, so any long value, even one with no digits at all, costs quadratic time (11 s for a 128 KB value with `\d{13,16}`). In v3, `@verifyCPF`, `@verifySSN` and `@verifySVNR` also let `^`, `\A`, `\b` and lookbehinds match at every byte offset, so a negated validation rule accepts arbitrary bytes in front of a valid number. Only sites with a rule that applies these operators to request data are exposed; neither `modsecurity.conf-recommended` nor OWASP CRS uses them.

**Behaviour change:** \A, \b, lookbehinds and ^ in the patterns of @verifyCPF / @verifySSN / @verifySVNR see the start of the value, not of every suffix; with several valid numbers TX.0 holds the first; SecPcreMatchLimit applies to the four operators, and a regex error sets TX:MSC_PCRE_ERROR / TX:MSC_PCRE_LIMITS_EXCEEDED and is neither a match nor a mismatch, as in @rx.

---

### GHSA-rhq8-q449-6r57: config loaded in pieces keeps the first SecRuleEngine and appends SecDefaultActions, block passes

- **Severity:** MEDIUM (CVSS: 5.9)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-rhq8-q449-6r57](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-rhq8-q449-6r57)

**Summary:** When a connector fills one libModSecurity rules set through more than one `msc_rules_add*()` call, or merges a child set with its parent through `msc_rules_merge()`, the pieces are not combined the way the same directives are combined inside one file. `RulesSetProperties::mergeProperties()` keeps every scalar the set already has, so the first piece that sets `SecRuleEngine`, `SecRequestBodyLimit`, `SecArgumentsLimit`, `SecPcreMatchLimit` or another limit wins and later ones are silently ignored: a `SecRuleEngine On` loaded after `modsecurity.conf-recommended` (which sets `DetectionOnly`) has no effect. It also appends the per-phase `SecDefaultAction` lists instead of replacing them, so a second `SecDefaultAction "phase:N,…,pass"`, such as the one in OWASP CRS's `crs-setup.conf.example`, follows an earlier `deny` default; every `block` rule then runs `deny` and then `pass`, and `pass` cancels the interruption. Those matches are neither blocked nor written to the error log. The connector for nginx loads each `modsecurity_rules_file` / `modsecurity_rules` directive separately and merges location and server contexts with `msc_rules_merge()`, so ordinary nginx configurations reach this. The attacker needs only ordinary requests but cannot create the condition; the same configuration written as one file with `Include` lines behaves correctly.

**Behaviour change:** A later SecRuleEngine, limit or SecDefaultAction takes effect (with a warning), and msc_rules_merge() keeps the inner context's SecDefaultAction unless it would turn an outer blocking default into pass; configurations that put an override before the main file to work around this must move it after the main file.

---

### GHSA-28fm-c3cp-5cjf: Multipart: unquoted boundary with tspecials or apostrophes is read differently by backends, hiding form fields from rules

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-28fm-c3cp-5cjf](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-28fm-c3cp-5cjf)

**Summary:** Both engines accept an unquoted multipart `boundary=` value that contains RFC 2045 tspecials (`( ) , / : = ?`), a space or apostrophes, use the whole value as the boundary and raise no flag. Many backends end an unquoted parameter value at the first tspecial (PHP and Rack at a comma, by their source; Python's `email` package and Werkzeug at any tspecial) or drop apostrophes and single quotes (Python's RFC 2231 handling; parsers that unquote `'…'` as well as `"…"`). The WAF and the application then split the same body at different delimiters. A part delimited by the backend's shorter boundary and placed inside a file part is file content for ModSecurity and an ordinary form field for the application, so no `ARGS`, `ARGS_NAMES` or `FILES` rule inspects it. A remote, unauthenticated client chooses the boundary, so no special configuration is needed; the backend must split the boundary differently and the application must be vulnerable to the hidden payload. With `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1, SQL injection, XSS and command injection fields and a `shell.php` upload pass with status 200 and no rule match.

**Behaviour change:** An unquoted boundary with a character that needs quoting sets MULTIPART_INVALID_QUOTING (400 from rule 200003); generators that put '=', ':' or '/' in an unquoted boundary (e.g. JavaMail-style `----=_Part_...`) get 400 too.

---

### GHSA-3f8r-632r-7f7r: Multipart: the filename* charset is ignored, so file-name rules and the field/file decision disagree with the backend

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-3f8r-632r-7f7r](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-3f8r-632r-7f7r)

**Summary:** In a multipart part header, `filename*=charset'language'value` names the charset of the file name. ModSecurity v2 and libModSecurity v3 record the charset (`MULTIPART_FILENAME_CHARSET`) but never apply it: they percent-decode the value and use the bytes as the file name. A backend that decodes the value with the charset the client named gets a different name. A remote, unauthenticated client can use this in two ways: label a name such as `shell.jsp` in EBCDIC (`IBM037`), UTF-7 or ISO-2022-JP so that `FILES` / `MULTIPART_FILENAME` rules see bytes that do not match while the backend stores `shell.jsp`; or use a value that decodes to an empty name in its charset (`iso-2022-jp''%1B%28B`, `utf-16''%FF%FE`) so that the engines treat the part as an upload while the backend reads it as an ordinary form field, keeping its content away from every `ARGS` rule. No error or strict flag is set, so the recommended configuration's rules 200002 and 200003 do not fire.

**Behaviour change:** A filename* charset other than utf-8, iso-8859-1 or us-ascii, and bytes 0x80-0x9F under iso-8859-1 or 0x80 and above under us-ascii, set MULTIPART_STRICT_ERROR (400 from rule 200003).

---

### GHSA-3whg-22vv-595h: SERVER_NAME keeps the Host header's letter case and trailing dot, so host-scoped rules can be skipped

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-3whg-22vv-595h](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-3whg-22vv-595h)

**Summary:** libModSecurity sets `SERVER_NAME` from the `Host` request header, cut at the first colon, and otherwise exactly as the client spelled it. Web servers lower-case the host name and drop a trailing dot before they choose the virtual host (nginx `ngx_http_validate_host()`, httpd `fix_hostname_non_v6()`), so `Host: ADMIN.EXAMPLE.COM` and `Host: admin.example.com.` reach the same site as `Host: admin.example.com`. A remote, unauthenticated client can therefore skip any rule scoped by `SERVER_NAME` with a case-sensitive or anchored comparison, for example `SecRule SERVER_NAME "@streq admin.example.com"` or the reference manual's own example `SecRule SERVER_NAME "hostname\.com$"`, while the request is still served by the protected site. The same split turns an IPv6 literal such as `[2001:db8::1]:8443` into `[2001`. Only deployments with their own rules on `SERVER_NAME` are affected; neither `modsecurity.conf-recommended` nor the OWASP CRS uses it. ModSecurity v2 takes the name from httpd and is not affected.

**Behaviour change:** SERVER_NAME is in lower case without a trailing dot, and an IPv6 literal keeps its brackets; rules that compare it with an upper-case literal or a case-sensitive regex no longer match.

---

### GHSA-4678-fgqf-c58f: SecParseXmlIntoArgs: XML attribute values and mixed-content text never reach ARGS, so with OnlyArgs they bypass every rule

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 3.0.15, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-4678-fgqf-c58f](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-4678-fgqf-c58f)

**Summary:** With `SecParseXmlIntoArgs On` or `OnlyArgs` (directive or `ctl:parseXmlIntoArgs`), an XML request body is turned into `ARGS` by a SAX handler that creates one argument per leaf element with that element's text. Attribute values are never read, and text inside an element that also has a child element is discarded. With `OnlyArgs` the document tree is not built, so `XML:/*` and `XML://@*` are empty and these values are in no parsed variable at all. Any client that can send an XML body can then put a payload in an attribute (`<user name="PAYLOAD">`) or next to an empty child (`<name>PAYLOAD<b/></name>`) and get it past every rule that reads `ARGS` or `XML`, including the CRS attack rules, with no `REQBODY_ERROR`. With `On`, the CRS still sees the values through `XML:/*` and `XML://@*`, but rules that target `ARGS` alone do not. The default (`Off`) is not affected.

**Behaviour change:** Attributes and namespace declarations become arguments (`<path>.@name`, `.@xmlns`, `.@xmlns:<prefix>`) and text next to child elements is added too, so such bodies produce more arguments, which count against SecArgumentsLimit.

---

### GHSA-4mh4-w2xj-wwww: XML request bodies: entities declared in the body's own DTD hide their content from XML rules

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-4mh4-w2xj-wwww](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-4mh4-w2xj-wwww)

**Summary:** The XML request body processor of ModSecurity v2 and libModSecurity v3 builds the document tree behind the `XML:` variable with libxml2's default options (no entity substitution, no DTD attribute defaults) and accepts it as soon as it is well formed. A remote, unauthenticated client can declare internal entities (and attribute-list defaults) in the body's own `DOCTYPE` so that the text and attributes the application reads are missing from, or split up in, what the `XML:/*` and `XML://@*` rules receive. With `modsecurity.conf-recommended` (`SecRuleEngine On`) and OWASP CRS at paranoia level 1, SQL injection, XSS, path traversal and command injection payloads that are denied when written out are passed with 200, `REQBODY_ERROR` at 0 and nothing logged. The payload reaches the application when its XML parser accepts a DOCTYPE and expands internal entities or applies attribute defaults, as Python's expat-based parsers do by default; parsers that refuse a DOCTYPE are not exposed. `SecXmlExternalEntity Off` does not help, because only entities declared inside the body are used.

**Behaviour change:** A body whose DOCTYPE has an internal subset (also an empty one) gets REQBODY_ERROR ("XML: DTD internal subset is not allowed."), denied with 400 by rule 200002.

---

### GHSA-6g2j-2436-v8x8: t:base64Decode truncates or skips Base64 with a stray byte, missing padding or a NUL, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Easton97-Jens](https://github.com/Easton97-Jens)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6g2j-2436-v8x8](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6g2j-2436-v8x8)

**Summary:** `t:base64Decode` hands the operator something other than what a lenient Base64 decoder in the application recovers when the encoded text is slightly malformed. ModSecurity v2 decodes only the part before the first byte outside the standard alphabet (a `.`, a space, a URL-safe `-` or `_`, a NUL) and returns that prefix as if it were the whole value. libModSecurity v3 since 3.0.15 leaves the value completely undecoded when the `=` padding is missing or there is one surplus character, and in every 3.x release it decodes only the part before the first NUL byte. A remote, unauthenticated client can therefore hide a Base64-wrapped payload from any rule that uses `t:base64Decode`, including OWASP CRS rules 934100, 934101 and 934160, while Python's `base64.b64decode()`, PHP's non-strict `base64_decode()` or Perl's `MIME::Base64` in the backend decode the full payload.

**Behaviour change:** T:base64Decode decodes the whole value and skips bytes outside the standard alphabet (including NUL, '-' and '_'); values that are not Base64 reach the operator decoded, use multiMatch to inspect both; t:base64DecodeExt is the URL-safe reading.

---

### GHSA-7fm7-grqq-f9x2: FULL_REQUEST and FULL_REQUEST_LENGTH leave out the request line, so the URI escapes rules and size limits written on them

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7fm7-grqq-f9x2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7fm7-grqq-f9x2)

**Summary:** `FULL_REQUEST` is documented as the request line, the request headers and the request body, and `FULL_REQUEST_LENGTH` as its length. libModSecurity v3 builds `FULL_REQUEST` from the headers and the body only, so a rule on `FULL_REQUEST` never sees anything sent in the method, the path or the query string, and `FULL_REQUEST_LENGTH` does not count them. ModSecurity v2 builds `FULL_REQUEST` correctly but computes `FULL_REQUEST_LENGTH` without the request line. A remote, unauthenticated client can therefore get a payload past a v3 rule written on `FULL_REQUEST` by putting it in the URL, and can get past a size limit written on `FULL_REQUEST_LENGTH` (both engines) by putting the bytes in the request line, up to what the web server accepts there (8190 bytes with httpd's default `LimitRequestLine`). Only deployments with their own rules on these variables are affected: neither `modsecurity.conf-recommended` nor the OWASP CRS uses them.

**Behaviour change:** FULL_REQUEST starts with the request line in the v2 layout and is also filled when request body access is off; FULL_REQUEST_LENGTH changes for every request.

---

### GHSA-82g5-vc3j-xfr5: XML bodies decoded in any declared encoding; ASCII-incompatible ones (KOI-7, ISO 646, EBCDIC) hide payloads

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-82g5-vc3j-xfr5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-82g5-vc3j-xfr5)

**Summary:** The XML request body processor creates its libxml2 parsers without an encoding and never looks at the `charset` of the `Content-Type` header, so the request body itself decides how its bytes are read. A remote, unauthenticated client can declare an encoding that is not ASCII-compatible, such as `encoding="KOI-7"`, `"LATIN-GREEK"` or `"ISO646-DE"`: digits and XML markup stay as they are, the document stays well-formed and `REQBODY_ERROR` stays 0, but the letters the rules see are Cyrillic or Greek, while an application that decodes the body as UTF-8 or by the HTTP charset reads the original ASCII attack. With `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1, `1 union select password from users` in an XML element is denied as `encoding="UTF-8"` and passes as `encoding="KOI-7"`. In libModSecurity v3 the opposite also happens for EBCDIC bodies: the whole body is converted with the EBCDIC table libxml2 guesses from the first four bytes, the code page named in the declaration is never applied, and characters such as `$` (IBM285) are read as something else, while a backend parser that honours the declaration reads them correctly. The bypass needs an application that is vulnerable to the payload and reads the body differently from the WAF; the available encoding names depend on the iconv/ICU converters installed with libxml2.

**Behaviour change:** An XML body in an ASCII-incompatible encoding (also Shift_JIS, Big5, GBK, GB18030, ISO-2022, UTF-7), or UTF-16 / UCS-4 without the matching byte order mark, gets REQBODY_ERROR ("XML: Unsupported character encoding."), denied with 400 by rule 200002.

---

### GHSA-925v-h679-9fj7: @inspectFile lets a request through when the approver times out, exits non-zero or cannot be waited for

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 3.0.16, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-925v-h679-9fj7](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-925v-h679-9fj7)

**Summary:** `@inspectFile` with an external approver, typically a virus-scanner wrapper on `FILES_TMPNAMES`, lets a request through when the approver does not deliver a usable verdict. In ModSecurity v2 an approver that produces no output within Apache's `Timeout` turns into a rule error: the rule is skipped, including for every remaining file of the request, so a client can put a slow-to-scan decoy in front of the real payload. In libModSecurity v3 since 3.0.16 the operator discards a reject verdict when the approver exits with a non-zero status, and discards every verdict when it cannot collect the approver's exit status, which happens in hosts that ignore SIGCHLD or reap children themselves (nginx workers install such a handler). In each case an upload the approver rejected, or never examined, passes the `deny` rule; v3 logs nothing, v2 logs only "Rule processing failed".

**Behaviour change:** The approver's verdict counts whatever its exit status; an approver that gives no verdict (start failure, read error, empty output) makes the rule match, so an approver outage blocks uploads under a deny rule.

---

### GHSA-9rc3-6x6f-c8qw: XML body processor treats a body libxml2 cannot decode as well-formed and empty, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9rc3-6x6f-c8qw](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9rc3-6x6f-c8qw)

**Summary:** The XML request body processor ignores the return value of libxml2's `xmlParseChunk()` and decides whether the body parsed only from the parser's `wellFormed` flag. When libxml2 cannot convert the body from its encoding, for example a UTF-16 body containing an unpaired surrogate, it stops and returns an error but (at least in libxml2 2.9.14) leaves `wellFormed` at 1 and produces no document. ModSecurity then reports a successful parse of an empty document: `REQBODY_ERROR` stays 0, rule 200002 of `modsecurity.conf-recommended` does not fire, every `XML:/*` target is empty, and nothing is logged. A remote, unauthenticated client can get the contents of an XML or SOAP body past all rules, including OWASP CRS, when the application's XML parser tolerates the undecodable bytes (Python's expat-based `xml.etree`, libxml2's in-memory `xmlReadMemory()` for bytes after the root element).

**Behaviour change:** Such a body is a parse failure (REQBODY_ERROR, 400 from rule 200002); on libxml2 2.15 it already failed closed.

---

### GHSA-fh6q-524m-g494: Multipart: a bare CR in a part header line is accepted, so a form field can be hidden from ARGS

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-fh6q-524m-g494](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-fh6q-524m-g494)

**Summary:** The multipart request body parser of both engines splits the body into lines at LF only and accepts a bare carriage return (0x0d not followed by LF) inside a part header line without an error or a strict-mode flag. Backends that end a header line at a bare CR, such as Python's `email` package (used by `cgi.FieldStorage`) and Werkzeug, then see different part headers than ModSecurity does. A remote, unauthenticated client can use this to deliver a form field to the application that ModSecurity files as an upload or reads as empty, so its value never reaches `ARGS` / `ARGS_POST`. `MULTIPART_STRICT_ERROR` and `REQBODY_ERROR` stay 0, so the strict-mode rules of `modsecurity.conf-recommended` (200002-200004) do not block the request either.

**Behaviour change:** A bare CR in a part header line (also a line ending in CR CR LF) sets MULTIPART_INVALID_PART and MULTIPART_STRICT_ERROR (400 from rule 200003).

---

### GHSA-g946-5f24-9jg5: XML body processor does not apply ATTLIST default attributes, so a DOCTYPE-declared value bypasses XML://@* rules

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-g946-5f24-9jg5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-g946-5f24-9jg5)

**Summary:** A remote, unauthenticated client can get an XML attribute value past every rule that inspects `XML://@*` by declaring it as an `<!ATTLIST>` default in the request body's own DOCTYPE and leaving it off the element. Both engines build the XML tree with a libxml2 push parser that does not apply attribute defaults, so the attribute is missing from the tree ModSecurity inspects, while a backend whose XML parser applies internal-subset defaults, as XML 1.0 section 5.1 requires, sees it. The body is well formed, `REQBODY_ERROR` stays 0, and nothing is logged. This works with `modsecurity.conf-recommended` and OWASP CRS at paranoia level 1. The same gap lets such attributes pass `@validateSchema` and `@validateDTD` in v3.

**Behaviour change:** A body whose DOCTYPE has an internal subset (also an empty one) gets REQBODY_ERROR ("XML: DTD internal subset is not allowed."), denied with 400 by rule 200002.

---

### GHSA-hjm5-7qww-m57w: SecParseXmlIntoArgs drops entity text from ARGS when DOCTYPE has an external id; OnlyArgs hides the payload

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 3.0.15, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-hjm5-7qww-m57w](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-hjm5-7qww-m57w)

**Summary:** With `SecParseXmlIntoArgs OnlyArgs` (set by the directive or by `ctl:parseXmlIntoArgs=OnlyArgs`), a remote, unauthenticated client can hide any text in an XML request body from every rule. The client puts the text in an internal entity and gives the DOCTYPE a `SYSTEM` or `PUBLIC` identifier: `<!DOCTYPE user SYSTEM "x" [<!ENTITY e "…">]><user><name>&e;</name></user>`. The parser that fills `ARGS` cannot resolve entities, libxml2 treats the unknown reference as a recoverable warning because the declaration could be in the external subset, and the argument is stored empty (or with only the text around the reference). `REQBODY_ERROR` stays 0 and nothing is logged, while a backend whose XML parser expands internal entities reads the full payload. Under `OnlyArgs` no other variable holds the text. With `SecParseXmlIntoArgs On` the text is still visible in `XML:/*`, so only rules that inspect `ARGS` alone miss it. The default `Off` is not affected.

**Behaviour change:** With SecParseXmlIntoArgs On|OnlyArgs, a body that uses a named entity from an external DTD (e.g. XHTML with &nbsp;) gets REQBODY_ERROR (400 from rule 200002).

---

### GHSA-mm72-hhwm-8428: Multipart: Content-Disposition filename written with a space after = or {, }, * unquoted turns a form field into an upload

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-mm72-hhwm-8428](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-mm72-hhwm-8428)

**Summary:** The multipart parsers of ModSecurity v2 and libModSecurity v3 accept a `filename` parameter in a part's `Content-Disposition` written in forms that other multipart parsers reject or read differently: a space or tab after the `=` (`filename= "x"`), and an unquoted value containing `{`, `}` or `*` (`filename={x}`, `filename=*`). The engine files such a part as an upload, so its content is never added to `ARGS` / `ARGS_POST`, and it raises no `MULTIPART_*` flag, so rules 200002 and 200003 of `modsecurity.conf-recommended` stay silent. A backend that ignores the malformed parameter, such as Werkzeug 2.3 and later (Flask) for the first two forms or Python's `email` package with a modern policy for `*`, hands the same content to the application as an ordinary form field. A remote, unauthenticated client can therefore send any form-field payload past every rule that inspects arguments, with `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1. The application must itself be vulnerable to the payload; backends that read these spellings as ModSecurity does are not affected.

**Behaviour change:** Whitespace around the `=` of `name` / `filename` / `filename*` is a Content-Disposition error; unquoted values with characters outside the RFC 9110 tchar set (minus `*` and `'`), a trailing ';' or whitespace after name / filename, and anything but "; " between the filename value and the next parameter set MULTIPART_INVALID_QUOTING; new rule 200016 in modsecurity.conf-recommended rejects `filename=` / `filename*=` inside a quoted part name; with PCRE1 without JIT a quoted part name over about 200 bytes hits the match limit (rule 200005); for .NET uploads see the GHSA-2c7f-4p3h-5444 entry.

---

### GHSA-p9mv-4x95-hm55: REQUEST_URI and REQUEST_FILENAME are wrong for absolute-form request targets, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-p9mv-4x95-hm55](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-p9mv-4x95-hm55)

**Summary:** When the request line uses the absolute form of the request target (`GET http://host/admin/users`), libModSecurity v3 leaves the scheme and host in `REQUEST_FILENAME` and `PATH_INFO` (and in `REQUEST_BASENAME` when the path is empty), and takes `REQUEST_URI` from the first `/` after `//` in the decoded target, query string included, so the query string can choose its value. These variables should hold the origin form: the path and the query, without scheme or host. A remote, unauthenticated client can therefore get past site rules and virtual patches written on these variables, and can make exclusions meant for other paths apply to its request. `ARGS` and `QUERY_STRING` are not affected, so OWASP CRS detection on arguments still runs; the bypass concerns rules keyed on the path.

**Behaviour change:** REQUEST_URI, REQUEST_FILENAME, PATH_INFO and REQUEST_BASENAME hold the origin form of an absolute-form target (no scheme://authority; an empty path is "/", or "*" for OPTIONS); rules that look for the scheme or host need REQUEST_URI_RAW or REQUEST_LINE; new rule 200017 in modsecurity.conf-recommended rejects request targets without a path; behind ModSecurity-nginx use it with connector 1.0.6 or later.

---

### GHSA-qgf7-g997-9888: Backslash escapes in a multipart Content-Disposition name rename the field or turn it into a file, with no strict error

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-qgf7-g997-9888](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-qgf7-g997-9888)

**Summary:** When ModSecurity v2 and libModSecurity v3 parse a double-quoted `name` in a multipart `Content-Disposition` header, they unescape `\\` and `\"` and keep a backslash before any other character, without setting `MULTIPART_INVALID_QUOTING`, so `MULTIPART_STRICT_ERROR` and the recommended rule 200003 stay silent. Backends read these escapes differently. A remote, unauthenticated client can send `name="i\d"`: ModSecurity files the value as `ARGS:i\d`, while a parser that implements quoted-pair (for example Python's `email` package) delivers the field `id`, so rules that select the argument by name (`ARGS:id`, `&ARGS:admin`, `ARGS_NAMES` deny-lists) miss it; this passes the OWASP CRS v4 at paranoia level 1. With `name="user[name]\\"; filename="a.txt"` ModSecurity closes the name after the escaped backslash, sees a `filename` parameter and treats the part as an upload, which takes it out of every `ARGS` rule, while a parser that knows only `\"` as an escape keeps reading the name and sees an ordinary form field; CRS rule 920120 rejects this second form.

**Behaviour change:** A part name with a backslash sets MULTIPART_INVALID_QUOTING (400 from rule 200003).

---

### GHSA-qgrh-jpmm-4gjv: Multipart: an empty filename* next to a filename keeps a form field out of ARGS

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 3.0.5, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [t3lesph0re](https://github.com/t3lesph0re), [firmansyahgavine](https://github.com/firmansyahgavine), [Felipe Zipitría](https://github.com/fzipi), [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer)
- **GitHub Advisory:** [GHSA-qgrh-jpmm-4gjv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-qgrh-jpmm-4gjv)

**Summary:** A remote, unauthenticated client can keep the value of any `multipart/form-data` field away from every `ARGS`, `ARGS_POST` and `ARGS_NAMES` rule by adding `filename="x"; filename*=UTF-8''` to the part's `Content-Disposition` header. Both engines accept the empty `filename*` value without setting any error or strict flag, and type the part as an upload because of the plain `filename`, so its content never reaches `ARGS`. Backends that let `filename*` replace `filename` (RFC 6266 §4.3) and treat a part with an empty file name as a form field, such as Go's `mime/multipart` (`ReadForm()`) and the multipart parsing of Django and Tornado, hand the same content to the application as an ordinary field. With `modsecurity.conf-recommended` (`SecRuleEngine On`) and OWASP CRS at paranoia level 1, an SQL injection or XSS payload that is denied with 403 in a plain field is answered with 200 in such a part, and nothing is logged.

**Behaviour change:** Both values are added to FILES and MULTIPART_FILENAME; when they differ, TX:MSC_MULTIPART_FILENAME_MISMATCH is set and rule 200005 of modsecurity.conf-recommended denies the request. .NET uploads (HttpClient) with a non-ASCII file name send an RFC 2047 encoded filename next to filename* and need the line SecRuleUpdateTargetById 200005 "!TX:MSC_MULTIPART_FILENAME_MISMATCH" after the Include of modsecurity.conf-recommended (see the comment there).

---

### GHSA-rgrg-m6jp-jjcg: t:compressWhitespace (v2, v3) and t:cmdLine/utf8toUnicode/cssDecode (v3) report rewritten values as unchanged; multiMatch skips them

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `>= 3.0.13, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-rgrg-m6jp-jjcg](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-rgrg-m6jp-jjcg)

**Summary:** With `multiMatch`, a rule runs its operator on the value before the transformations and after every transformation that changed it. Several transformations rewrite the value but report it as unchanged: `t:compressWhitespace` in both engines when a single tab, newline, carriage return, vertical tab, form feed (or, in v2, NBSP) is turned into a space, and in libModSecurity v3 since 3.0.13 also `t:cmdLine` (case-only changes and same-length rewrites), `t:utf8toUnicode` (a dropped lone lead byte or NUL) and `t:cssDecode` (a removed backslash before a non-hex character). The rule then never tests the rewritten value. A remote, unauthenticated client can get a payload past a site rule that combines one of these transformations with `multiMatch` and whose pattern depends on the normalised form, for example `union%09select` against `@contains union select`. Nothing is logged. The OWASP CRS v4.30.0 uses `multiMatch` in 8 rules, none with `compressWhitespace`; 930110 uses `t:cmdLine` last, but its pattern does not depend on case, so CRS detection is not affected.

**Behaviour change:** More multiMatch stages are tested; with OWASP CRS, 930110 can score 20 instead of 15 (as v2 and Coraza already do).

---

### GHSA-v36c-6mp3-f3p9: t:removeComments drops the rest of the value at the first -- or # instead of at the end of that line: rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-v36c-6mp3-f3p9](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-v36c-6mp3-f3p9)

**Summary:** `t:removeComments` treats a SQL `--` or shell `#` line comment as running to the end of the whole value: it drops every byte after the marker, including the following lines. SQL engines end such a comment at the newline and execute what follows. A remote, unauthenticated client can therefore hide a payload from every rule that applies `t:removeComments` by putting `--` (or `#`) and a newline in front of it; the operator sees only the text before the marker, while the application receives the full value. The OWASP CRS does not use this transformation, so the exposure is in site-specific rules and virtual patches that do.

**Behaviour change:** The text after the line feed is kept ("a -- x\nb" gives "a \nb", was "a ").

---

### GHSA-vfrh-2w66-6rp2: @inspectFile approver judges only part of the value (cut at NUL, or not run when over the argv size limit): rule bypass

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Easton97-Jens](https://github.com/Easton97-Jens)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-vfrh-2w66-6rp2](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vfrh-2w66-6rp2)

**Summary:** When `@inspectFile` hands request content (rather than a temporary file name) to its approver, the approver may judge only part of it. In ModSecurity v2 a Lua approver receives the value only up to its first NUL byte. In libModSecurity v3 an external approver receives the value as one process argument: it sees only the bytes before the first NUL, and a value of 131072 bytes or more (the Linux limit for one argument) makes the program fail to start, which the operator reports as "no match". A remote, unauthenticated client can therefore put one NUL byte in front of the content the approver would reject, or pad the value, and the request passes the rule without any log entry while the backend receives the full content. This needs a non-default rule that applies `@inspectFile` to request content; approvers on `FILES_TMPNAMES` receive a path the engine generates and are not affected.

**Behaviour change:** With an external approver, a value with a NUL byte matches without running the approver; @inspectFile on FILES_TMPNAMES is not affected.

---

### GHSA-wwwj-74pc-mqg6: t:base64DecodeExt: incomplete fix for GHSA-4j47-8qcr-jf59, a stray '=' still empties the decoded value (and over-reads in v2)

- **Severity:** MEDIUM (CVSS: 5.8)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-11-10 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Rieee-delrey](https://github.com/Rieee-delrey), [Andy Pitcher](https://github.com/andypitcher), [Superbot Helper](https://github.com/superbot-helper)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-wwwj-74pc-mqg6](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-wwwj-74pc-mqg6)

**Summary:** `t:base64DecodeExt` still discards the entire decoded value when the input contains a single `=` after the first digit of a 4-digit group. This is the issue described in GHSA-4j47-8qcr-jf59. That advisory lists 2.9.15 and 3.0.17 as patched, but the change shipped in those releases (5583b835 in v2, 562b3521 in v3) only added `-` and `_` to the decoding table. The padding abort is unchanged in v2.9.15, v3.0.17 and on the current `v2/master` and `v3/master` branches, and the PoC of GHSA-4j47-8qcr-jf59 (`dzBzV==YWxlcnQoMSk=`) still decodes to an empty string.

**Behaviour change:** For malformed input only, t:base64DecodeExt returns the decoded payload where it returned an empty value (stray '=', trailing '9'); '-' and '_' keep their URL-safe meaning.

---

### GHSA-44gg-v9jw-j7ch: multipart form fields are not counted by SecArgumentsLimit or ARGS_COMBINED_SIZE

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-44gg-v9jw-j7ch](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-44gg-v9jw-j7ch)

**Summary:** `SecArgumentsLimit` and the `ARGS_COMBINED_SIZE` variable are maintained in one place, `Transaction::addArgument()`, and the multipart body processor is the only body processor that does not go through it. Any remote client can therefore send form fields as `multipart/form-data` instead of urlencoded and get past both: one transaction stores and evaluates far more arguments than the configured limit, and rules on `ARGS_COMBINED_SIZE` (such as OWASP CRS 920390, "Total arguments size exceeded") see an empty value. Under `modsecurity.conf-recommended` as shipped (`DetectionOnly`) with CRS v4.30.0, one 1.1 MB request with 20000 empty multipart fields costs 10.7 s of CPU and 45000 fields (2.5 MB) cost 42 s; the same fields urlencoded are cut at 1000 and take 0.14 s. No memory corruption is involved.

**Behaviour change:** With SecArgumentsLimit set, multipart form fields over the limit are not added to ARGS / ARGS_POST and set REQBODY_ERROR (rule 200002), as urlencoded and JSON arguments already did.

---

### GHSA-6xv7-6fhc-jqxq: Lua m.setvar() does not store its value as given (cut at NUL; v2 also parses +/- and macros), bypassing rules

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-6xv7-6fhc-jqxq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-6xv7-6fhc-jqxq)

**Summary:** The Lua API function `m.setvar(name, value)` does not store the value the script passes. Both engines read it as a C string, so the stored value ends at the first NUL byte, although `m.getvar()` gives scripts the full value and the `setvar` action stores NUL bytes correctly. ModSecurity v2 additionally hands the value to the `setvar` action's executor, which reads it as rule syntax: a leading `+` or `-` turns it into a counter change (the stored value becomes `0`), and every `%{...}` is macro-expanded (an unresolved macro becomes empty). When a site's Lua script decodes or unpacks request data and stores it for later rules, a remote, unauthenticated client decides what those rules see: `x\0<script>…` is stored as `x`, `-<script>…` as `0`, and `<!--%{--><script>…<!--}-->` as `<!---->`. The request is forwarded unchanged, so the application receives the full payload. The condition is a Lua-enabled build and a site script that stores request-derived data with `m.setvar()`; `modsecurity.conf-recommended` and the OWASP CRS do not use Lua.

---

### GHSA-m5gx-rm2g-vhx4: Multipart field and file names written as RFC 2047 encoded-words are inspected encoded and raise no error flag

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-m5gx-rm2g-vhx4](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-m5gx-rm2g-vhx4)

**Summary:** A double-quoted multipart field name or file name written as an RFC 2047 encoded-word (`name="=?UTF-8?B?…?="` or `name="=?UTF-8?Q?id?="`) is handed to the rules as its literal encoded text, and no multipart error flag is raised, so `MULTIPART_STRICT_ERROR` and `REQBODY_ERROR` stay 0 and the recommended rules 200002 and 200003 do not fire. A backend that decodes encoded-words reads the decoded name. A remote, unauthenticated client can therefore send a field that the application receives as `id` but that rules on `ARGS:id` never inspect, or put a payload into a field name (`ARGS_NAMES`) that the OWASP CRS would block in clear. Decoding was shown for Python's `email` package with `policy.HTTP` or `policy.default`; other stacks were not tested. Field values are still inspected, under the encoded name.

**Behaviour change:** A quoted part name with an encoded-word sets MULTIPART_INVALID_QUOTING (400 from rule 200003); a site that excludes MULTIPART_INVALID_QUOTING also loses this check.

---

### GHSA-vf75-9r8x-6pq3: FILES_TMPNAMES keyed by temp file path, not field name, so per-field @inspectFile never runs

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-vf75-9r8x-6pq3](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-vf75-9r8x-6pq3)

**Summary:** libModSecurity v3 stores each `FILES_TMPNAMES` entry with the temporary file's path as its key, while `FILES`, `FILES_NAMES`, `FILES_SIZES` and `FILES_TMP_CONTENT` are keyed by the form field name, as `FILES_TMPNAMES` is in ModSecurity v2. A rule that scans the uploads of one form field, such as `SecRule FILES_TMPNAMES:avatar "@inspectFile av-scan.lua" …`, loads without error but never gets a value, so its anti-virus or content check never runs and any client that can post the form gets its file past it. Exclusions by field name (`!FILES_TMPNAMES:avatar`, `ctl:ruleRemoveTargetById`) are ignored for the same reason. The condition is `SecTmpSaveUploadedFiles On` or `SecUploadKeepFiles On` plus a rule that selects `FILES_TMPNAMES` by field name; rules on the whole collection work, `modsecurity.conf-recommended` enables neither directive, and the OWASP CRS does not use this variable. Rule sets moved from ModSecurity v2 are the most likely to be affected.

**Behaviour change:** `FILES_TMPNAMES:<field>` and `FILES_TMPNAMES:/regex/` match by field name, and rule messages name `FILES_TMPNAMES:<field>` instead of `FILES_TMPNAMES:/tmp/...`

---

### GHSA-wmv5-gp2j-p998: a multiMatch rule stores and logs one message per match without a limit (memory and log amplification)

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-wmv5-gp2j-p998](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-wmv5-gp2j-p998)

**Summary:** A rule with `multiMatch` stores one rule message in the transaction and writes one error-log line for every match, and nothing limits how many matches one rule can produce: the client chooses that number. ModSecurity v2 has no limit either: it logs one message for every matching value of any rule, and with `multiMatch` for every matching transformation stage. With `modsecurity.conf-recommended` and the OWASP CRS v4.31.0 at paranoia level 1, one 130 KB XML request makes the worker grow by about 170 MB and write about 37 MB to the error log and 37 MB to the audit log; CRS rule 930110 alone logs 50,830 times. The request is still blocked with 403, and in `DetectionOnly` it is answered 200 with the same cost. The cost is linear in the request size, bounded by `SecRequestBodyNoFilesLimit`, and paid again by every concurrent request. There is no memory corruption.

**Behaviour change:** A rule keeps and logs at most 100 messages per transaction, then one message that further matches are not logged; anomaly scores and other actions are unchanged.

---

### GHSA-2292-qq94-gv8r: Multipart: unmatched-boundary search looks only at the first 4 KB of a line, hiding a mid-line boundary

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-27 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-2292-qq94-gv8r](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2292-qq94-gv8r)

**Summary:** The multipart parser flags `MULTIPART_UNMATCHED_BOUNDARY` when part data contains `--` followed by the boundary in the middle of a line, so that rule 200004 rejects a body a lenient backend would split differently. The search only looks at one 4096-byte parser buffer that begins a line. When a line is longer than the buffer, the rest of the line is not searched, and a boundary split across two buffers is not found either. A remote, unauthenticated client can put about 4 KB of filler in a file part followed by `--boundary` and a form part; ModSecurity keeps it all as file content, nothing is flagged, and a backend that accepts a boundary that does not start a line reads an ordinary form field that no `ARGS` rule has inspected. The backend must accept such a boundary, and the application must be vulnerable to the hidden payload.

**Behaviour change:** "--" + boundary inside a line (e.g. in an uploaded file) sets MULTIPART_INVALID_PART and MULTIPART_STRICT_ERROR; with a boundary of one or two characters this is more likely in ordinary text.

---

### GHSA-2939-fr28-hww6: one blank after ! loads the operator field as a negated @rx that matches nearly every value

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-2939-fr28-hww6](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2939-fr28-hww6)

**Summary:** A single blank between `!` and the operator in a quoted `SecRule` operator field, as in `"! @beginsWith /admin"`, makes libModSecurity v3 load the whole field as a negated implicit `@rx` on the literal text ` @beginsWith /admin`. That regular expression matches practically every value, so an "everything except …" exception written this way (`skipAfter`, `skip`, `allow`, `ctl:ruleRemoveById`, `ctl:ruleEngine=Off`) applies to nearly all traffic, and requests get past the rules it was meant to guard. With no blank, or with two or more, the named operator loads as intended; ModSecurity v2 skips any number of blanks. The rule loads without error or warning and passes `modsec-rules-check`. No request can cause this on its own; it needs this spelling in a site rule. Neither `modsecurity.conf-recommended` nor OWASP CRS uses it.

**Behaviour change:** "! @op ..." with exactly one blank or tab after ! loads @op (and "! ^re" a negated @rx on "^re"), as with no blank or two blanks; "! ", "!\t" and "! !@rx a" now fail to load.

---

### GHSA-2qcj-gv95-j6mv: SecArgumentSeparator is silently ignored when followed by a blank, CR or comment

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-2qcj-gv95-j6mv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-2qcj-gv95-j6mv)

**Summary:** A `SecArgumentSeparator` line is silently dropped by the libModSecurity v3 configuration parser when the unquoted separator is followed by a blank, a tab, a CR or a comment, or when the separator is an unquoted comma. The configuration loads without an error (`modsec-rules-check` prints `Test ok.`), and query strings and urlencoded bodies keep being split on `&`. On a site whose application splits parameters on another character such as `;`, a remote, unauthenticated client can send `a=1;b=<payload>`: the application receives `b`, while ModSecurity sees one argument `a` whose value holds the rest, so `b` is hidden from rules that address it by name, from rules anchored to the start of a value, and from everything once `a` has an exclusion. Changing the `&` in `modsecurity.conf-recommended` to `;` and saving the file with CRLF line endings is enough to trigger it.

**Behaviour change:** A separator followed by a blank, a tab or a CR, single-quoted, or an unquoted comma is applied, and other text after it fails the load; configurations that loaded with such a line ran with '&'.

---

### GHSA-3qj7-7m5f-hp4v: quoted, regex and lookaround collection key selectors silently load as different targets

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-3qj7-7m5f-hp4v](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-3qj7-7m5f-hp4v)

**Summary:** The rule-file scanner of libModSecurity v3 cuts collection key selectors such as `ARGS:'/regex/'`, `ARGS:/regex/` and `REQUEST_HEADERS:'Name'` in three ways that silently change what a rule inspects. Two quoted regex selectors in one target list are merged into one selector, and every target written between them is dropped. A regex selector that contains `=` (any positive lookahead or lookbehind) is loaded as a literal key that never matches. A key written in single quotes keeps its quotes and never matches. Each rule loads without a message. A remote client can then send a payload in the variables the rule no longer inspects, and it passes the rule; quoted or lookaround exclusions exclude nothing. This affects site-written rules that use these spellings. `modsecurity.conf-recommended` contains none, and the OWASP CRS contains no affected one: CRS 3.3 uses quoted regex selectors such as `&TX:'/WEB_ATTACK/'`, but only one per target list, which libModSecurity v3 reads correctly.

**Behaviour change:** Such selectors load as written, so quoted exclusions start excluding; a malformed quoted key fails the load.

---

### GHSA-44j9-r678-m47c: Response body not inspected when the response Content-Type has whitespace before the ';'

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-44j9-r678-m47c](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-44j9-r678-m47c)

**Summary:** ModSecurity v2 and libModSecurity v3 take the media type of a response from its `Content-Type` header by cutting at the first `;`, without removing the whitespace in front of it. For `Content-Type: text/html ; charset=utf-8`, which RFC 9110 allows, the media type becomes `text/html ` with a trailing space, the lookup in `SecResponseBodyMimeType` fails, and the response body is not inspected, even though `text/html` is listed. Every `RESPONSE_BODY` rule is then off for that response, including the OWASP CRS outbound rules for SQL error, source code and web shell leakage (950-956). Nothing is logged except a debug line. A client gains something when the protected application or a backend writes its header this way and leaks what those rules would have blocked, or when the client can influence the response `Content-Type` itself (see Impact).

**Behaviour change:** RESPONSE_CONTENT_TYPE holds the media type without surrounding blanks.

---

### GHSA-47mw-9m43-92jv: t:utf8toUnicode appends a raw lead byte after overlong UTF-8 sequences, letting payloads bypass CRS rules

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-47mw-9m43-92jv](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-47mw-9m43-92jv)

**Summary:** For an overlong UTF-8 sequence (or an encoded surrogate), `t:utf8toUnicode` first writes the decoded `%uXXXX` and then appends the raw lead byte of the sequence, so `c0 bc` becomes `%u003c` followed by `0xc0`. After `t:urlDecodeUni` every character of a payload written in overlong form is followed by a `0xc0`/`0xc1` byte, which breaks the patterns of the rules that use this chain. A remote, unauthenticated client can get SQL injection, command injection, path traversal and `javascript:` payloads past the OWASP CRS at paranoia levels 1 and 2 by writing each character as an overlong sequence; only rule 920250 matches, below the default anomaly threshold. This only helps the attacker when the backend decodes overlong UTF-8 to the short character.

**Behaviour change:** Overlong and surrogate sequences become only their %uXXXX; sequences above U+10FFFF are left undecoded.

---

### GHSA-5xf6-vj93-f8mr: Multipart: a second filename after an empty first one is not rejected as a duplicate, so a form field is filed as an upload

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `>= 3.0.17, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-5xf6-vj93-f8mr](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-5xf6-vj93-f8mr)

**Summary:** Since the fix for GHSA-5pww-8rfg-9crf, a multipart part whose `Content-Disposition` repeats the `filename` parameter is rejected as a duplicate (`MULTIPART_STRICT_ERROR`, rule 200002 / 200003). Both engines decide whether `filename` was already seen by testing whether the stored value is non-empty, so `filename=""; filename="a.pdf"` is not a duplicate: the second value replaces the first and the part is an upload named `a.pdf`, with no flag set. A backend that keeps the first of two equal parameters reads an empty file name and treats the part as an ordinary form field. A remote, unauthenticated client can therefore deliver a form-field value that no `ARGS` rule inspected, and that passes a site rule restricting upload names. The same test guards `filename*`. The application must itself be vulnerable to the payload, and its multipart parser must keep the first parameter and treat an empty file name as "no file"; Python's `email` package does.

**Behaviour change:** A Content-Disposition that repeats name, filename or filename* after an empty first value is a duplicate (REQBODY_ERROR, MULTIPART_STRICT_ERROR), as a repeated non-empty value already was.

---

### GHSA-7q3j-r64m-8gqp: Multipart: boundary test skips lines of 3 bytes or less, so a short delimiter line hides later parts from rules

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-7q3j-r64m-8gqp](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-7q3j-r64m-8gqp)

**Summary:** The multipart parser of both engines compares a line with the boundary, or flags it as an unmatched boundary, only when `strlen()` of the line is greater than 3. A delimiter line that measures 3 bytes or less is therefore stored as part data without any flag: `--` LF (the delimiter of an empty boundary), or `--a` NUL CRLF after a one-character boundary (`strlen()` stops at the NUL). A backend that reads such a line as a delimiter sees the parts after it as form fields, while ModSecurity files them as content of the current part. A remote, unauthenticated client chooses the boundary and the line, so no special configuration is needed; the backend must accept the short delimiter, and the application must be vulnerable to the hidden payload. With `modsecurity.conf-recommended` and the OWASP CRS, the hidden fields reach no `ARGS` or `FILES` rule and `REQBODY_ERROR`, `MULTIPART_STRICT_ERROR` and rule 200004 stay silent.

**Behaviour change:** A bare "--" line (e.g. an SQL comment line or a "-- " signature separator in a text field) sets MULTIPART_UNMATCHED_BOUNDARY: 2 inside a part when a valid boundary follows, 1 before the first boundary.

---

### GHSA-9cv2-877h-9hmm: JSON body processor accepts an unterminated string after the top-level value without REQBODY_ERROR; tail uninspected

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9cv2-877h-9hmm](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9cv2-877h-9hmm)

**Summary:** The JSON request body processor accepts a body made of one complete JSON value followed by a double quote that is never closed, such as `{}"&q=<script>…`. Everything after the quote is left unparsed and creates no argument, yet `REQBODY_ERROR` is 0, so neither the argument rules nor the parse-error rule of `modsecurity.conf-recommended` (200002) fire. Other trailing data (`{}x…`, `{}"…"`) is correctly rejected. Any unauthenticated client can send such a body; it matters where the backend reads the raw body as something other than JSON, for example a form parser on a path where the JSON processor is forced, or a deployment that allows only `application/json` bodies.

---

### GHSA-9mcv-6mfg-5rh7: Multipart: the filename* language is not checked, so quotes or parameters in it split the header differently

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `>= 3.0.17, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9mcv-6mfg-5rh7](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-9mcv-6mfg-5rh7)

**Summary:** The multipart parser of ModSecurity v2 and libModSecurity v3 validates the charset and the value of `filename*=charset'language'value` character by character, but accepts any byte except `'` as the language, including `"`, `\`, `;`, `=` and blanks. A remote, unauthenticated client can therefore put a lone double quote, or complete header parameters such as `; filename="shell.php"; x=`, into the language. ModSecurity then splits the `Content-Disposition` header differently from backends that treat `'` as an ordinary character and `"` as a quote: it can see a file upload where the backend sees a form field (so the field's content never reaches `ARGS`), or file the upload under a harmless name while the backend uses a hidden `filename="shell.php"`. No error or strict flag is set.

**Behaviour change:** A filename* language with any byte other than an ASCII letter, digit or '-' is a Content-Disposition error (-17) and sets MULTIPART_INVALID_QUOTING.

---

### GHSA-g6w5-g5v7-94m5: Cookie parsers drop a cookie with an empty name together with its value, so REQUEST_COOKIES rules never see it

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `>= 3.0.4, <= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-g6w5-g5v7-94m5](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-g6w5-g5v7-94m5)

**Summary:** The cookie parsers of ModSecurity v2 and libModSecurity v3 discard a cookie piece whose name is empty, together with its value. The value reaches neither `REQUEST_COOKIES` nor `REQUEST_COOKIES_NAMES`, no error variable is set, and nothing is logged. A remote, unauthenticated client can therefore put XSS, SQL injection or other payloads into such a piece and get them past every rule that inspects the cookie collections, with `modsecurity.conf-recommended` and OWASP CRS at paranoia level 1. The backend still sees the payload if it reads the raw `Cookie` header or uses a cookie parser that keeps it: Django's `parse_cookie()` returns it as the cookie named `""`, and Python's `http.cookies` reads it as part of the preceding cookie when ModSecurity v2 cut the header where Python does not. CRS removes `REQUEST_HEADERS:Cookie` from most of its header targets because the cookie collections are meant to cover it; only a few rules that read the raw header (for example 930100, 932170, 933170) still see the payload.

**Behaviour change:** REQUEST_COOKIES and REQUEST_COOKIES_NAMES can hold an entry with an empty name.

---

### GHSA-h297-22wh-624q: a pending skipAfter or skip is not cleared at phase end, so all rules of later phases are skipped

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Tom Sommer](https://github.com/tomsommer), [Ervin Hegedüs](https://github.com/airween), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-h297-22wh-624q](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-h297-22wh-624q)

**Summary:** In libModSecurity v3 a `skipAfter` or `skip` action that has not finished when its phase ends is carried over into the following phases of the same transaction. If the operator's rule set contains one such rule (a `skipAfter` whose `SecMarker` is missing, misspelt, defined earlier in the configuration or given as a rule id, or a `skip:N` with fewer than N rules left in its phase), any client that makes that rule match gets every rule of every later phase skipped: request body inspection, the CRS blocking evaluation and the response rules. The configuration loads without a warning, and nothing is logged below debug level 9. The reference manual and ModSecurity v2 treat both actions as phase-local. `modsecurity.conf-recommended` and OWASP CRS do not contain such a rule; the precondition is a site rule of this shape.

**Behaviour change:** The rules of the following phases run again for rule sets with an unmatched skipAfter or an oversized skip; a skipAfter that no SecMarker follows in the configuration loaded so far gives a load warning (the configuration still loads).

---

### GHSA-jc9j-wm7g-6mf3: a tab before the request Content-Type media type skips request body parsing, hiding ARGS

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-jc9j-wm7g-6mf3](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-jc9j-wm7g-6mf3)

**Summary:** libModSecurity v3 selects the request body processor by comparing the start of the `Content-Type` value with `multipart/form-data` and `application/x-www-form-urlencoded`, without removing leading whitespace; the recommended rules that select the JSON and XML processors are anchored on the same untrimmed value. A remote, unauthenticated client can put a horizontal tab before the media type (`Content-Type:<TAB>application/x-www-form-urlencoded`): no processor is selected, the body is not parsed, `ARGS`, `ARGS_POST`, `FILES` and `XML` stay empty, and `REQBODY_ERROR` is 0, so the recommended backstop rules stay silent. A backend that follows HTTP's whitespace rules strips the tab and parses the body normally. A default OWASP CRS v4 installation is not affected, because rule 920470 rejects the header; deployments with their own or another vendor's rules are. Whether the tab reaches the library depends on the connector and web server.

**Behaviour change:** REQUEST_HEADERS values lose leading and trailing SP / HTAB, and so do the values derived from them (AUTH_TYPE, REMOTE_USER, SERVER_NAME, cookies, the multipart boundary); CRS rule 920470 no longer fires on a leading tab in Content-Type.

---

### GHSA-r2fc-q8vq-3p5r: t:cssDecode treats only LF as a CSS newline; CR, CRLF and FF split keywords such as url( and @import

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner, [Nathan](https://github.com/nexrin)
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-r2fc-q8vq-3p5r](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-r2fc-q8vq-3p5r)

**Summary:** `t:cssDecode` recognises only LF as a CSS newline. CSS has four: LF, CRLF (one unit), CR and FF. After a hex escape the decoder skips exactly one whitespace byte, so a CRLF loses only its CR: `@\69<CR><LF>mport` decodes to `@i<LF>mport`, while a browser reads `@import`. After a bare backslash it treats only LF as a line continuation, so `\<CR>`, `\<CR><LF>` and `\<FF>` keep the newline bytes in the value. A remote, unauthenticated client can therefore send a CSS keyword such as `url(` or `@import` that a rule applying `t:cssDecode` sees split by a newline byte, while the browser that receives the same bytes in a style sheet or `style` attribute reads it intact. The request passes the rule with no match and no error flag. This matters for sites with their own rule that applies `t:cssDecode` without `t:jsDecode` before it, in front of an application that places request data in a CSS context; the OWASP CRS is not affected, because all its `t:cssDecode` rules run `t:jsDecode` first.

---

### GHSA-rc8j-45h6-f49q: t:sqlHexDecode pairs the digits of an odd-length 0x literal from the left, allowing rule bypass

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-rc8j-45h6-f49q](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-rc8j-45h6-f49q)

**Summary:** `t:sqlHexDecode` decodes SQL `0x…` hexadecimal literals by pairing their digits from the left. MySQL, MariaDB and SQL Server read a literal with an odd number of digits as if it had an extra leading `0` (`0xaaa` is `0x0aaa`). A remote, unauthenticated client can therefore write a hex-encoded payload with one digit fewer (or one more) than the even spelling: the database reads the intended string, preceded by one byte from 0x00 to 0x0f such as a tab or a newline, while the rule sees nibble-shifted bytes in which no part of the payload survives. A one-digit literal such as `0x9` is not decoded at all. This affects only rules that apply `t:sqlHexDecode`; neither `modsecurity.conf-recommended` nor the OWASP CRS uses it. The application must itself be open to SQL injection on such a database.

**Behaviour change:** An odd-length 0x literal is read with an implied leading 0 and 0x9 decodes to a tab.

---

### GHSA-x7fw-2fmw-2rgh: XML request bodies declared as version 1.1 are parsed by XML 1.0 rules, so U+0085 / U+2028 line ends hide white space from rules

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-x7fw-2fmw-2rgh](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-x7fw-2fmw-2rgh)

**Summary:** The XML request body processors of ModSecurity v2 and libModSecurity v3 accept a document that declares `version="1.1"`, but libxml2 implements only XML 1.0: it prints a warning ("Unsupported version '1.1'") and parses the document by the 1.0 rules. XML 1.1 makes U+0085 (NEL) and U+2028 line ends that the parser turns into a line feed (and into a space inside attribute values); XML 1.0 treats them as ordinary characters. So the rules inspect `XML:/*` and `XML://@*` with the raw `C2 85` bytes where an XML 1.1 parser gives the application white space. Neither CRS's `\s` nor `@detectSQLi` treats those bytes as white space. `REQBODY_ERROR` stays 0, so rule 200002 does not fire. A remote, unauthenticated client can therefore get SQL-injection and command-injection payloads that depend on white space past `modsecurity.conf-recommended` with the OWASP CRS at paranoia level 1, against a backend that parses the body with an XML 1.1 processor (Apache Xerces, the JDK's built-in parser). Backends built on libxml2 or expat read the body as ModSecurity does and are not affected.

**Behaviour change:** An XML body declared with a version other than 1.0 gets REQBODY_ERROR.

---

### GHSA-xxww-r6jm-qh9p: t:htmlEntityDecode does not decode semicolon-less &lt, &gt, &quot, &amp before a letter or digit, allowing XSS rule bypass

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-xxww-r6jm-qh9p](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-xxww-r6jm-qh9p)

**Summary:** `t:htmlEntityDecode` decodes `&lt;img` and `&lt img` to `<img`, but leaves `&ltimg` unchanged. The HTML standard lists `amp`, `gt`, `lt`, `nbsp`, `quot` and `shy` also without the semicolon, and its tokenizer takes the longest listed name, so a standard decoder (Python's `html.unescape()`, `html.parser`) turns `&ltimg` into `<img`. A remote, unauthenticated client can therefore hide `<`, `>`, `"` and `&` from every rule that relies on `t:htmlEntityDecode` by writing these references without the semicolon directly before a letter or digit, which is the case for the `<` of every opening tag. With `modsecurity.conf-recommended` and the OWASP CRS at paranoia level 1, `&ltimg src=&quotx&quotonerror=&quotalert(1)&quot&gt` passes with no rule matching, while the same markup with semicolons is denied. The precondition is an application that entity-decodes the value with such a decoder and uses the result as markup; a browser alone does not render the semicolon-less form as a tag.

**Behaviour change:** &amp, &gt, &lt, &nbsp, &quot and &shy are decoded by longest prefix (&ltimg gives <img, &lte=1 gives <e=1).

---

### GHSA-8xhq-p394-q6fp: Lua m.getvar() returns no value instead of nil for an absent variable, so Lua rules can fail open

- **Severity:** LOW (CVSS: 3.7)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-11-26 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-8xhq-p394-q6fp](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-8xhq-p394-q6fp)

**Summary:** In builds with Lua, `m.getvar()` pushes `nil` but tells Lua it returned zero values when the requested variable is absent (v2: also when its name cannot be resolved; v3: when the value is empty). Assigning the result to a local hides this, but when the call is passed directly as the last argument of `tostring()`, `tonumber()`, `type()` or `string.format("%s", …)`, the script fails with "bad argument … (value expected)". A failed `SecRuleScript` or Lua `@inspectFile` script counts as "no match", so its `deny` does not run, and every check later in the same script is skipped. A remote client triggers this by leaving out (or, on v3, emptying) the header, argument or cookie the script reads. Only custom Lua rules of this shape are affected; neither `modsecurity.conf-recommended` nor the OWASP CRS ships Lua rules.

---

### GHSA-gp35-rwgg-2p8w: SharedFiles::write() can write audit log records without holding the file lock, so records interleave

- **Severity:** LOW (CVSS: 3.7)
- **Affected Versions:** `<= 3.0.18`
- **Timeline:** OSS Scanner finding on 2026-10-28 | Advisory opened on 2026-12-15 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-gp35-rwgg-2p8w](https://github.com/owasp-modsecurity/ModSecurity/security/advisories/GHSA-gp35-rwgg-2p8w)

**Summary:** `SharedFiles::write()`, the function that appends Serial audit log records, Concurrent audit log index lines and debug log lines to a file shared by all worker processes, protects each message only with an `fcntl()` record lock and does not check whether it got the lock. The lock belongs to the process, not the thread, so in a host where several processes each run several threads, a second thread of the same process writes without waiting, and the first thread's unlock releases the lock for both. Separately, when a signal installed without `SA_RESTART` interrupts the wait, `fcntl()` fails with `EINTR` and the record is written anyway. In both cases a record longer than the 4096-byte stdio buffer is written in several `write()` calls and another process can append its record between them. Records are then damaged: a line-by-line reader misses some of them, and in `SecAuditLogFormat JSON` some lines are not valid JSON. A remote, unauthenticated client can make this more frequent with parallel logged requests carrying one long header, but cannot choose which record is damaged.

**Behaviour change:** All writes of one process to shared log files take turns on one mutex, so a writer stuck on one file also delays the other log files of that process.

## ModSecurity-nginx

Both advisories in this section are fixed in **ModSecurity-nginx 1.0.6**: [release notes and downloads](https://github.com/owasp-modsecurity/ModSecurity-nginx/releases/tag/v1.0.6). Use it together with libmodsecurity3 3.0.19.

### GHSA-9f3j-c4wv-h6jg: ModSecurity-nginx 1.0.5: a failed If-Match with a stalled 412 page lets the phase 4 denied response body through

- **Severity:** MEDIUM (CVSS: 5.3)
- **Affected Versions:** `= 1.0.5`
- **Timeline:** OSS Scanner finding on 2026-12-12 | Advisory opened on 2026-12-17 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9f3j-c4wv-h6jg](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-9f3j-c4wv-h6jg)

**Summary:** In ModSecurity-nginx 1.0.5, a remote, unauthenticated client can read a response body that the phase 4 rules deny. The client sends a request with a failing `If-Match` (or `If-Unmodified-Since`) and stalls the write of nginx's 412 page; over HTTP/2 it is enough to open the stream with an initial window of 0. nginx then sends the original body behind the 412 page, and the connector forwards it without giving it to libModSecurity. This works for static files, `autoindex` listings, cache hits, and cacheable responses of `scgi_pass` and `uwsgi_pass` locations with a cache. The only trace is an audit record of a 412.

**Behaviour change:** Data that follows the end of a response is no longer sent behind the page, whether or not an intervention came before it.

---

### GHSA-9mwg-4g8r-7jrf: a request denied by ModSecurity reaches a backend through error_page to a named location or post_action

- **Severity:** MEDIUM (CVSS: 4.0)
- **Affected Versions:** `<= 1.0.5`
- **Timeline:** OSS Scanner finding on 2026-12-12 | Advisory opened on 2026-12-19 | Published on 2026-12-21
- **Reported by:** Anthropic's OSS Scanner
- **Fixed by / Contributors:** [Ervin Hegedüs](https://github.com/airween), [Tom Sommer](https://github.com/tomsommer), [Felipe Zipitría](https://github.com/fzipi)
- **GitHub Advisory:** [GHSA-9mwg-4g8r-7jrf](https://github.com/owasp-modsecurity/ModSecurity-nginx/security/advisories/GHSA-9mwg-4g8r-7jrf)

**Summary:** In ModSecurity-nginx up to and including 1.0.5, a request that ModSecurity has denied can still be passed to a backend when nginx runs the request through its phases a second time: through an `error_page` for the deny status that points to a named location which passes the request on, or through a `post_action`.

**Behaviour change:** A custom page for a ModSecurity deny served from a named location, static, try_files or proxied, is replaced by nginx's own page unless that location, and every location the request goes on to, has "modsecurity off" of its own; "modsecurity off" at the server or http level does not count; a post_action location where the module is on, or only inherits "off", no longer gets denied requests; "return" or a rewrite redirect in the named location and error_page to a URI still serve the configured page, the latter without the request body.

## Conclusion & Acknowledgments

We would like to thank everyone who took part in these releases: everyone who reported these issues responsibly, wrote or tested fixes, and reviewed the changes in the private advisory forks. Besides Felipe, Tom and Hiroaki, the advisories credit [t3lesph0re](https://github.com/t3lesph0re), [firmansyahgavine](https://github.com/firmansyahgavine), [Kyle Wu](https://github.com/kylekkkk61), [Moritz Theile](https://github.com/Moritz-cmd), [brakogh](https://github.com/brakogh), [Abraham](https://github.com/Hamibubu), [kuzushi](https://github.com/kuzushi), [Rieee-delrey](https://github.com/Rieee-delrey), [Andy Pitcher](https://github.com/andypitcher), [Superbot Helper](https://github.com/superbot-helper), [Easton97-Jens](https://github.com/Easton97-Jens) and [Nathan](https://github.com/nexrin); thank you all. Please upgrade to mod_security2 2.9.17, libmodsecurity3 3.0.19 and ModSecurity-nginx 1.0.6.

Once again I would like to thank my employer, [Digitalwave](https://modsecurity.digitalwave.hu) [Hungary](https://www.digitalwave.hu/en/services/modsecurity) Kft., for supporting this work: most of my part in these releases was done during working hours, and without their support these releases would not have come together either.

Ervin Hegedüs
