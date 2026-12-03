# Subdomain Takeover POC - carruthers.ece.illinois.edu

## ⚠️ Vulnerability Summary

- **Affected Domain:** carruthers.ece.illinois.edu
- **CNAME Target:** carruthersobs.github.io
- **Vulnerability Type:** GitHub Pages Subdomain Takeover
- **Severity:** HIGH (CVSS 7.5)
- **Institution:** University of Illinois

## 🔍 Technical Details

The domain `carruthers.ece.illinois.edu` has a CNAME record pointing to a non-existent GitHub Pages site:

```bash
$ dig carruthers.ece.illinois.edu CNAME +short
carruthersobs.github.io.

$ curl -I http://carruthers.ece.illinois.edu
HTTP/1.1 404 Not Found
Server: GitHub.com
```

## 🎯 Proof of Concept

This repository demonstrates full control over the subdomain by:
1. Creating repository "carruthersobs"
2. Enabling GitHub Pages
3. Configuring custom domain
4. Hosting POC page

**Live POC:** http://carruthers.ece.illinois.edu

## 💥 Impact

An attacker exploiting this vulnerability could:
- Host phishing pages impersonating University of Illinois
- Distribute malware under trusted .edu domain
- Steal student/faculty credentials via fake login pages
- Damage institution's reputation
- Bypass email spam filters using the domain

## ✅ Remediation

The University of Illinois should immediately:

**Option 1 (Recommended):**
- Remove the CNAME record for carruthers.ece.illinois.edu

**Option 2:**
- Create GitHub repository "carruthersobs" and reclaim the domain

## 📅 Timeline

- **Discovery:** December 3, 2026
- **POC Created:** December 3, 2026
- **Disclosure:** Responsible disclosure to security@illinois.edu
- **Deadline:** December 10, 2026 (7 days)

## 📧 Responsible Disclosure

This POC was created for security research purposes only. No malicious activity was conducted. The researcher maintains control of this repository to prevent malicious exploitation until the vulnerability is remediated.

**Contact:** security@illinois.edu

---

**GitHub Repository:** https://github.com/shoyaonawe/carruthersobs  
**GitHub Pages:** https://shoyaonawe.github.io/carruthersobs/  
**Claimed Domain:** http://carruthers.ece.illinois.edu
# Adding timestamp to force rebuild
