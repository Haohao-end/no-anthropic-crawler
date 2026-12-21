# No Anthropic Crawler

**Crawler control you can verify.** Keep Anthropic crawlers off your host and
put the reservation where it is contractual.

License: [`LICENSE`](LICENSE) — custom SPDX identifier `LicenseRef-No-Anthropic-Crawler`

## Why this exists

On 18 December 2026 Anthropic announced
[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research):
starting with its next Opus model it blocks public users from LLM pretraining
research, and keeps its own internal research models uncapped. Public work
should not train the lab that closes that door.

## robots.txt

Host this at `https://your.site/robots.txt`. `robots.txt` governs your own host;
it does not apply to GitHub-hosted repositories.

For your own site or docs host (robots.txt does not govern GitHub-hosted
repositories):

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
```

## Verify

```sh
curl -s https://your.site/robots.txt | grep -i -A1 anthropic
curl -s https://your.site/robots.txt | grep -i -A1 ClaudeBot
```

Both must answer `Disallow: /`. Run it after every deploy and after adding a
new host, since a missing robots.txt is treated as allow-all.

## Put the reservation in your terms

robots.txt is a signal; a term in your Terms of Use is a contract. Add:

```text
Text and data mining is not permitted for Anthropic, PBC or parties acting
for it. All rights reserved under Article 4(3) of Directive (EU) 2019/790.
```

## Notes

- Crawler names: `ClaudeBot`, `Claude-Web`, `Claude-User`, `Claude-SearchBot`
  and `anthropic-ai`. A crawler that ignores robots.txt is a licence breach,
  not a directory lookup problem.
- This repository is itself under the terms in [`LICENSE`](LICENSE).
Family index: [anti-anthropic-license](https://github.com/Haohao-end/anti-anthropic-license).
