# llms-txt-php-starter — Technical SEO, AEO & GEO Starter for PHP Sites

Minimal, dependency-free PHP + Apache starter patterns for AI Search Readiness (ChatGPT Search, Perplexity, Claude, and Google AI Overviews), maintained by **[Yasin Arafat](https://yasinarafat.net/)**.

## Free Online Generator & Live Reference
- 🛠️ **Free Browser-Based `/llms.txt` & `robots.txt` Generator:** [yasinarafat.net/tools/llms-txt-generator/](https://yasinarafat.net/tools/llms-txt-generator/)
- 📊 **15-Point AEO Readiness Self-Audit Scorer:** [yasinarafat.net/tools/aeo-readiness-checklist-scorer/](https://yasinarafat.net/tools/aeo-readiness-checklist-scorer/)
- 📘 **Full 2027 AEO & GEO Guide:** [yasinarafat.net/blog/aeo-geo-bangladesh-2027-guide/](https://yasinarafat.net/blog/aeo-geo-bangladesh-2027-guide/)
- 📄 **Live Production Examples:** [yasinarafat.net/llms.txt](https://yasinarafat.net/llms.txt) · [yasinarafat.net/pricing.md](https://yasinarafat.net/pricing.md)

## 1. RFC 9309-Safe `robots.txt` (Avoid the Named-Group Override Bug)
Never put `Allow: /` inside separate named `User-agent: Googlebot` / `OAI-SearchBot` groups without repeating your `Disallow:` rules—under RFC 9309, a named group completely replaces `User-agent: *`. Use ONE clean wildcard block:

```txt
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/
Disallow: /storage/
Disallow: /includes/

Sitemap: https://example.com/sitemap.xml
```

## 2. Serve `/llms.txt` & `/pricing.md` with Proper Headers (`.htaccess`)
```apache
<IfModule mod_headers.c>
    <FilesMatch "^(robots\.txt|llms\.txt|llms-full\.txt|pricing\.md)$">
        Header set Content-Type "text/plain; charset=utf-8"
        Header set Cache-Control "public, max-age=3600"
    </FilesMatch>
</IfModule>
```

## 3. Link Discovery Files in `<head>`
```html
<link rel="alternate" type="text/plain" title="LLMs Information" href="https://example.com/llms.txt">
<link rel="alternate" type="text/markdown" title="Pricing" href="https://example.com/pricing.md">
```

## Maintainer
Built by **[Yasin Arafat](https://yasinarafat.net/about/)** — B.Sc. in CSE (AIUB), Cisco CCNA, Technical SEO/AEO/GEO Specialist & Offline POS/ERP Developer (`@yasinarafathub`).
