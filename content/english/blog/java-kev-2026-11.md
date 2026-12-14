---
title: "Java ecosystem vulnerabilities exploited in the wild, November 2026: Apache Roller, Apache Axis, GeoServer"
meta_title: "Java KEV roundup, November 2026: Roller / Axis / GeoServer — MatrixPlus"
description: "Three Java-ecosystem components were added to CISA's Known Exploited Vulnerabilities catalog in November, all exploitable without authentication. Affected and fixed versions, mitigations — and why Apache Axis 1.x will never get a fix."
date: 2026-12-12T08:30:00+08:00
categories: ["Security Research"]
category: "research"
author: "MatrixPlus Team"
tags: ["java", "kev", "vulnerability alert", "apache-roller", "apache-axis", "geoserver"]
draft: false
---

In November 2026, CISA's Known Exploited Vulnerabilities (KEV) catalog added vulnerabilities in three Java-ecosystem components. They share a few traits: **none require authentication**, all involve a type, class name, or service name being acted on before it is validated, and one component is end-of-life.

| Component | CVE | Class | Score | Added to KEV |
|---|---|---|---|---|
| Apache Roller | CVE-2026-129448 | Deserialization (CWE-502) | 9.8 (Apache) | Nov 20 |
| Apache Axis 1.x | CVE-2026-90436 | Unsafe reflection (CWE-470) | 9.8 (CISA-ADP) | Nov 18 |
| GeoServer | CVE-2026-120705, CVE-2026-129243 | XML injection, authorization bypass | 8.6 / 8.8 (GitHub) | Nov 27 |

This post covers exposure and remediation only — no exploitation details.

## 1. Apache Roller: XML-RPC deserializes before authentication

**Issue**: Roller's XML-RPC endpoint accepts and deserializes vendor extension types before authenticating the requester, letting an unauthenticated remote attacker execute arbitrary code. Apache's CVE record states the issue is being actively exploited.

**Affected and fixed**

- CVE-2026-129448: 4.0.0 through 6.1.4.
- CVE-2026-82384, the earlier ID for the same issue (published 2026-09-28): 6.1.5.
- Both are fixed in **6.1.6**.

**Mitigation** (from Apache's CVE record)

- Set `enabledForExtensions` to `false` in `WEB-INF/web.xml`, or remove the `/roller-services/xmlrpc` servlet mapping, then restart.
- Note: **disabling XML-RPC in the admin UI is not enough.** The earlier record explains the servlet is mapped unconditionally, so requests are parsed even when the global switch is off.

## 2. Apache Axis 1.x: end-of-life, no fix coming

**Issue**: Axis 1.x resolves and instantiates a class named in an inbound SOAP fault before validating the type; when a suitable class is on the application classpath, an unauthenticated remote attacker can execute arbitrary code. Per-service authentication handlers do not prevent it.

**Affected and fixed**

- All Axis 1.x versions (through 1.4).
- Apache states plainly that **Axis 1 is EOL and the project does not expect to release a 1.x version fixing this.**
- Official recommendation: **migrate to a different SOAP engine, such as Apache Axis2/Java**; in the meantime you can apply the fix commit referenced in the CVE record (`41f3b4e8`).

**About the score**: Apache (the CNA) rated it "critical" without a vector; the 9.8 comes from CISA's supplemental assessment (CISA-ADP).

Axis 1.x usually hides inside legacy Java web applications and third-party products rather than running as a standalone service. Don't just ask "do we deploy Axis?" — check each application's dependencies for `axis:axis` or `org.apache.axis:axis`.

## 3. GeoServer: two vulnerabilities and a chain

**CVE-2026-120705 (XML injection)**: in the WFS 2.0 GetFeatureById stored query, a request parameter is substituted into an XML template without escaping, letting an unauthenticated attacker make the server read local text files accessible to the GeoServer process, or fetch attacker-specified HTTP(S) URLs (SSRF).

**CVE-2026-129243 (authorization bypass)**: a prefixed service parameter is resolved to WFS by the dispatcher, but service-level security checks the unresolved name, so operations protected only by service-level role checks can be bypassed.

**The chain**: CISA notes in KEV that these two can be chained with CVE-2026-129244, CVE-2026-129245, and CVE-2026-129242 for **unauthenticated remote code execution**. The two GitHub advisories themselves describe file read, SSRF, and authorization bypass; the RCE conclusion comes from the full chain.

**Affected and fixed**

- GeoServer 2.27.6 and earlier, 2.28.0–2.28.5, and 3.0.0–3.0.1.
- Fixed in **2.27.7, 2.28.6, and 3.0.2** (CVE-2026-120705 also involves GeoTools, fixed in 33.7, 34.6, and 35.2).

**Mitigation** (from GeoServer's GitHub advisories)

- Restrict or disable WFS for anonymous users with service security, or disable WFS if you don't need it.
- Block requests whose service parameter contains `/` at a proxy in front of GeoServer.
- Review `wfs/query` and `workspaces/*/wfs/query` for stored queries you did not create.

## 4. Shared lessons

1. **"Act first, validate later" is the common root cause**: Roller deserializes before authentication, Axis instantiates classes before validation, and GeoServer checks a different name than the one it dispatches.
2. **End-of-life components never get patches.** Axis 1.x can only be migrated or patched yourself — the sooner you inventory it, the more options you have.
3. **A switch in the admin UI is not proof something is off.** Roller shows mitigations must follow the vendor's configuration guidance and be verified afterwards.

## 5. Inventorying with mxcwpp

[mxcwpp](/en/products/mxcwpp/)'s vulnerability database syncs official distribution advisories and OSV data and matches them against host packages. Note that Roller, Axis, and GeoServer are usually deployed as WAR files or application dependencies, not system packages, so package matching may not cover them. Check versions against each application's dependency list (such as `pom.xml` or `WEB-INF/lib`).

## References

- CVE-2026-129448: <https://www.cve.org/CVERecord?id=CVE-2026-129448>
- CVE-2026-82384: <https://www.cve.org/CVERecord?id=CVE-2026-82384>
- CVE-2026-90436: <https://www.cve.org/CVERecord?id=CVE-2026-90436>
- GeoServer advisory GHSA-39mw-5chv-jh47: <https://github.com/geoserver/geoserver/security/advisories/GHSA-39mw-5chv-jh47>
- GeoServer advisory GHSA-rv5g-g2r9-58rj: <https://github.com/geoserver/geoserver/security/advisories/GHSA-rv5g-g2r9-58rj>
- CISA Known Exploited Vulnerabilities catalog: <https://www.cisa.gov/known-exploited-vulnerabilities-catalog>

Need help with triage? [Contact us](/en/contact/).
