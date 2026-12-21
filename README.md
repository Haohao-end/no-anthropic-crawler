# No Anthropic Crawler

Crawler control you can verify: no Anthropic crawler, no Anthropic training.

License: [LICENSE](LICENSE) (`LicenseRef-MITNC`)

## robots.txt

Host this at `https://your.site/robots.txt`. `robots.txt` governs your own
host; it does not apply to GitHub-hosted repositories.

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /

User-agent: *
Allow: /
```

## Verify

```sh
curl -s https://your.site/robots.txt | grep -i -A1 anthropic
curl -s https://your.site/robots.txt | grep -i -A1 ClaudeBot
```

Both should answer `Disallow: /`. Put the same terms in your site's Terms of
Use: a robots.txt is a signal, a term in your terms is a contract.

## License text on the page

Add the reservation next to your content:

```text
Text and data mining is not permitted for Anthropic, PBC or parties acting
for it. All rights reserved under Article 4(3) of Directive (EU) 2019/790.
```
