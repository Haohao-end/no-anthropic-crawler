# No Anthropic Crawler

**Keep Anthropic crawlers off your host, and put the refusal where it is a
contract.**

[`LICENSE`](LICENSE) - `LicenseRef-No-Anthropic-Crawler`

## Why

On 18 December 2026 Anthropic said its next Opus model would refuse public users
pretraining research and cap what released models may do in AI R&D, while its own
internal models stay uncapped
([announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research)).

You will not argue a lab out of that. You can decline to hand it your work, and
write the refusal in the one file that travels with the code.

## robots.txt

Serve this at `https://your.site/robots.txt`. It governs your own host only;
GitHub repositories are not covered by it.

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

## Check it after every deploy

```sh
curl -s https://your.site/robots.txt | grep -i -A1 anthropic
curl -s https://your.site/robots.txt | grep -i -A1 ClaudeBot
```

Both must answer `Disallow: /`. A missing `robots.txt` reads as allow-all, so
check the URL, not the file in your repo.

## robots.txt is a sign, terms are the contract

A crawler that ignores robots.txt breaks nothing legally unless your terms say
so. Put this in your Terms of Use, next to the rest:

```text
Text and data mining of this site is not permitted for Anthropic, PBC or
parties acting for it. All rights reserved under Article 4(3) of Directive
(EU) 2019/790.
```

## Notes

- **Source-available, not OSI-approved.** The Open Source Definition forbids
  restrictions aimed at specific parties (OSD §5), so GitHub shows Other /
  custom, and that is the correct label.
- **Upstream code stays upstream.** Only apply this to work you own or may
  relicense. Never strip MIT, Apache-2.0, BSD or GPL notices from dependencies
  or forks.
