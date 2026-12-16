# robots.txt

## What is robots.txt?

It's a plain text file that lives at the **root** of a web server — always accessible at *https://target.com/robots.txt*. It follows the **Robots Exclusion Protocol (REP)**, a convention dating back to 1994. When a crawler (Googlebot, Bingbot, etc.) arrives at a site, its **very first request** is a *GET /robots.txt* — before touching anything else.

## What it contains

```text
User-agent: *
Disallow: /admin/
Disallow: /backup/
Allow: /api/public/
Crawl-delay: 10
Sitemap: https://example.com/sitemap.xml
```

The directives you'll encounter:

**User-agent:** — targets a specific bot or *\** for all bots. **Disallow:** — tell bots NOT to crawl this path. Empty value = allow everything. **Allow:** — overrides a Disallow for a specific sub-path. **Sitemap:** — points to the XML sitemap (useful in recon!). **Crawl-delay:** — ask bots to wait N seconds between requests (not universally honoured).

## Why it's important

Normally it's used by site owners to:

- Prevent crawling of duplicate/thin content (saves crawl budget)
- Keep admin panels, staging paths, and internal APIs out of search indexes
- Reduce server load from aggressive bots

## 🔥 Security & Pentesting Insights

This is where it gets interesting for you:

**1. It's a recon cheat sheet.** Disallowed paths are essentially the admin saying **"please don't look here"** — which in attacker language means **"look here first."** Paths like */admin/*, */internal-api/*, */staging/*, */backup/*, */config/* are common finds.

**2. It is NOT a security control.** Compliance is completely voluntary. Malicious bots, pentesters, and scanners ignore it entirely. It's a polite request, not a firewall.

**3. Historical versions are cached.** Check *web.archive.org/web/\*/https://target.com/robots.txt* — old versions often expose paths that have since been deleted but may still exist on the server.

**4. Index ≠ Crawl.** Google can still **index** and **show** a Disallowed URL in search results if another site links to it. Disallow only stops crawling, not indexing.

**5. First recon step in bug bounty.** Before you even run ffuf or gobuster, check *robots.txt* + *sitemap.xml*. You get a free partial sitemap of sensitive paths the devs themselves labeled.

## Your Pentest Recon Checklist for robots.txt

```bash
# Step 1 — fetch it
curl https://target.com/robots.txt
# Step 2 — check historical versions
# Visit: https://web.archive.org/web/*/https://target.com/robots.txt
# Step 3 — add Disallowed paths to your wordlist and fuzz them
# Extract all Disallow paths and test if they're actually protected
```

**Remember:** *robots.txt* tells you where the secrets **might** be. It does NOT protect them. A */admin/* in Disallow means nothing if there's no auth on that route. Your job is to verify. 🎯

Now — back to your HTTP foundations. Before we go further, I still need those three diagnostic answers from our last session: **HTTP request flow**, **HTTP vs HTTPS**, and **what ports are and how they work**. Drop your answers. ⚡

![robots.txt disallowing /cc6b1.html](images/robots/robots-txt.png)

Figure: <http://fickle-tempest.picoctf.net:59649/robots.txt>

This is a picture from a challenge called where are the robots.
