---
name: sharp-search
description: Read-only web search and page-to-Markdown fetch through the sharp-search Docker container (private SearXNG plus a fetcher that gets past JavaScript bot checks, Anubis, Akamai and Reddit). Use when the built-in web_search or fetch_content fails, returns a bot check, a CAPTCHA page, HTTP 403/429 or an empty page, or when the user asks for sharp-search. Not for clicking, typing, forms, logins, screenshots or any page interaction; use agent-browser for those.
compatibility: Needs Docker (rootless daemon on this machine) and python3.
---

# sharp-search

A command-line client for the `sharp-search` MCP server. Each call starts a short-lived, locked-down container (read-only, no capabilities, 512 MB). The container image is pinned by SHA-256 digest (`@sha256:...`), so Docker verifies the container checksum on pull and rejects any modified image even if the owner overwrites a tag. It cannot click, log in, or keep cookies between calls.

## When to use which tool

| Need | Tool |
|---|---|
| Ordinary search or page read | built-in `web_search` / `fetch_content` first |
| Page blocked: bot check, CAPTCHA, 403/429, empty page, Reddit | **sharp-search** |
| Click, type, submit forms, log in, screenshots, multi-step browsing | `agent-browser` |

## Commands

Run the script relative to this skill directory:

```bash
scripts/sharp-search search "rust async runtime comparison" --limit 5
scripts/sharp-search fetch https://www.reddit.com/r/programming/
scripts/sharp-search fetch https://example.com/long-page --offset 40000
```

- `search`: returns the title, URL and snippet of each result. `--limit` accepts 1 to 20 (default 8). It doesn't support `!!` bang shortcuts.
- `fetch`: returns the page as Markdown, in chunks of 40,000 characters. If more text remains, the output ends with `Use offset=N to continue`. Run the same URL again with `--offset N`. Each call downloads the page again because nothing is cached between calls.
- `--no-fallbacks`: by default, a blocked page is retried as the Slack or iMessage link previewer. Pass this flag to skip that, for example when the site's terms matter.
- Only public http(s) URLs work. Private and local IPs are refused.

Exit code 0 means success and the text is on stdout. Exit code 1 means the tool reported an error, such as an unreadable page or a non-text type, and the message is on stdout. Any other failure prints a `sharp-search:` message on stderr.

## Indeed jobs to CSV

```bash
scripts/indeed-jobs "python developer" "Remote" -o jobs.csv
scripts/indeed-jobs python Jakarta --domain id.indeed.com --sort date --days 3
```

- Columns: `title,company,location,pay,extra,job_id,url`. `pay` is the salary on the card (e.g. "Rp. 6.000.000 - Rp. 7.000.000 a month"), empty when the card shows none. `extra` holds badges such as "Often responds in 3 days", the job type and "+N" (more job types). Without `-o`, the CSV goes to stdout.
- Page 1 only (about 15 jobs). Indeed asks for sign-in on later pages, so vary the query, `--sort` or `--days` to get more.
- No per-job details, because `viewjob` pages return HTTP 403.
- The company/location split is a heuristic, so check odd rows (e.g. "AMAGI Indonesia" comes out as company "AMAGI", location "Indonesia").
- Exit codes: 0 ok (also when Indeed says the search matched no jobs: header only, `0 jobs` on stderr), 1 fetch failed, 2 sign-in wall, 3 no job cards found (layout may have changed).

## Troubleshooting

- `Cannot connect to the Docker daemon` or `no response from the container`: start the daemon in the background with `docker-rootless-start`, wait about 5 seconds, then retry.
- The first call after a reboot may pull the image (about 300 MB). A search takes about 3 to 10 seconds because SearXNG starts each time.
- `No results found. Engines that failed: ...` means the public search engines rate-limited the request. Retry later or fall back to `web_search`.

## Privacy

Search queries go to public engines (Google, Bing, DuckDuckGo, Yahoo, etc.) from this machine's IP. Fetched sites see the same IP. The tool has no telemetry.
