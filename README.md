# No Anthropic Crawler

**Crawler rules for self-hosted sites.** Anthropic and parties acting for it receive no license.

[Full terms](LICENSE) · `LicenseRef-No-Anthropic-Crawler`

Merge [robots.txt](robots.txt) into the root rules for each host. Preserve existing groups and review conflicting Allow rules. These directives request exclusion from training crawls, user retrieval and search indexing. They do not control github.com or authenticate clients.

Check the deployed file against your merged local copy from the same directory.

```sh
curl -fsSL https://example.org/robots.txt | diff -u robots.txt -
```

[Anthropic crawler documentation](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
