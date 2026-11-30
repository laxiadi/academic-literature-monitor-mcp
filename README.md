> **This is an independent tool and is not affiliated with or endorsed by Crossref.**

# Academic Literature Monitor MCP (Crossref API, Unofficial)

Unofficial MCP server by **LAX Labs**. Not affiliated with or endorsed by Crossref.

This server exposes the public [LAX Labs Academic Literature Monitor](https://apify.com/laxlabs/academic-literature-monitor) Actor over MCP. It is a literature monitor for Crossref academic papers and scholarly metadata via the official Crossref REST API. Search scholarly works by topic, institution, funder or ORCID and get clean DOI metadata — title, journal, publisher, dates, funders, license and a DOI link — with no abstracts and no author personal details.

This repository holds only this README, the MCP Registry manifest (`server.json`) and the MIT license. The Actor source is not published here.

## What it does

- 🔎 **Search** Crossref scholarly works by topic, affiliation, funder, ORCID (as a filter only), work type and publication date, or look up a single DOI and its DOI metadata.
- 🔗 **DOI links** are always written as `https://doi.org/…`, following Crossref display guidelines.
- 📊 **Author count only** in version 1: author names, ORCID, affiliations and e-mails are not included.
- 🚫 **No abstracts.** Publisher or author copyright may apply to abstracts, so they are dropped entirely (not even an empty `abstract` field).
- 📈 A simple **rule-based relevance score** (0–100) compares your query with the title. No AI is used.
- 🤖 Two MCP tools for AI agents: `search_papers` and `get_paper_by_doi` on `/mcp` (Standby or `mode: mcp`).

## How to connect

### Hosted Streamable HTTP

This Actor runs in **Standby** (server) mode and speaks MCP over **Streamable HTTP** at `/mcp`. It is intended to run as a **single-tenant** Server Actor: the server starts in *your* Apify account. Running a tool needs your Apify account.

The hosted URL is:

```text
https://laxlabs--academic-literature-monitor.apify.actor/mcp
```

Never paste an API token into chat or into this repository. Put your Apify token in the MCP client `Authorization` header as `Bearer <YOUR_APIFY_API_TOKEN>`. Prefer a scoped token from Apify Console → Settings → API & Integrations.

Example client config:

```json
{
  "mcpServers": {
    "academic-literature-monitor": {
      "url": "https://laxlabs--academic-literature-monitor.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

### Apify MCP endpoint

You can also connect through the [Apify MCP server](https://docs.apify.com/platform/integrations/mcp) and attach this Actor as a tool:

```text
https://mcp.apify.com?tools=laxlabs/academic-literature-monitor
```

Finding a tool and reading Actor details work without authentication; **running a tool needs your Apify account**.

You can also start the Actor in Standby, or set `mode` to `mcp` on a run, and point your client at `/mcp`.

## Pricing

Checked against the public Apify Store API on 30 November 2026. The Actor is currently **free** on the Store (pricing model `FREE`; the store page shows "Pay per usage"). Event pricing is **not applied**. You currently pay only for your own Apify platform usage (compute and storage), including Standby time while the MCP server is running and idle time until the Standby timeout. There is no platform charge when the server is not running. Apify bills in USD.

This file is not a pay-per-event price list. No event prices are live.

Store page: [https://apify.com/laxlabs/academic-literature-monitor](https://apify.com/laxlabs/academic-literature-monitor)

## Coverage and limitations

- Up to 1,000 results per run, newest Crossref registration (`created`) first, using cursor pagination (Crossref does not allow sorting by publication date together with a cursor). This is a “newest matching” feed, not a relevance ranking; `lax_relevance_score` is a separate title-to-query comparison (0–100).
- Only public Crossref bibliographic metadata. No full text, no TDM/full-text links, no unstructured references, no login, no other sources (OpenAlex, arXiv and PubMed are out of scope for version 1).
- Requests inside a run are limited to 2 per second in the polite pool, or 1 per second in the public pool, with concurrency 1 and back-off on 429/403/5xx.
- Personal data that might appear in a title or funder string is not always detectable.

## Source attribution and disclaimer

Source: Crossref REST API (https://www.crossref.org), queried live at run time. Crossref states that bibliographic metadata consists of facts that are not subject to copyright, and that Crossref-generated data is released into the public domain (CC0). Abstracts may be subject to publisher or author copyright and are not included. DOIs are shown as full https://doi.org/ links. LAX Labs selects, filters and reformats the records; author names, ORCID iDs, affiliations and e-mail addresses are omitted in version 1; relevance scores are computed by LAX Labs with rule-based logic, and no AI is used. Crossref metadata is deposited by publishers and may be incomplete or contain errors; check the work via its DOI. This is an independent tool by LAX Labs. It is not affiliated with, sponsored by or endorsed by Crossref, and "Crossref" is used only to identify the data source.

A shorter version of this notice is written in every result row and as the first line the Actor writes to the run log: `Privacy: https://apify.com/laxlabs/academic-literature-monitor#privacy-note`. Fields starting with `lax_` are LAX Labs' own and are not Crossref content.

<a id="privacy-note"></a>

## Privacy note

- **What we read:** public bibliographic metadata from the official Crossref REST API only. No login, no scraping of pages behind a login.
- **What we leave out:** abstracts; author names; ORCID; affiliations; author e-mails (even if the source returns them); full-text/TDM links; unstructured references. We do not enrich records from other sources and we do not build contact or lead lists.
- **ORCID search:** you may filter by ORCID to follow publications. The filter is not written to the dataset, and the Actor does not accumulate a personal profile across runs.
- **Polite pool:** requests identify this Actor to Crossref with a User-Agent and a LAX Labs contact address, as Crossref recommends. The address is sent to Crossref only. You may optionally set **Contact e-mail** on a run so Crossref can reach you instead; that address is never logged and never written to the dataset. If no valid contact address is configured, the Actor uses Crossref's public pool at a lower rate.
- **Your copies:** results of a tool call are stored in *your* Apify account. You decide what you do with the results and you are the controller of your copies. LAX Labs does not receive your results or your Apify token. This server never logs tokens or Authorization headers.
- **Contact and removal:** LAX Labs maintains this Actor. For privacy questions, objections or removal requests, e-mail whitesqualll+privacy@gmail.com. We reply within one month at the latest. Please do not post personal data in the Issues tab; it is public and is for non-personal topics only.

## Support

Questions, bugs or feature requests: open an issue on the Actor's **Issues** tab at [https://apify.com/laxlabs/academic-literature-monitor](https://apify.com/laxlabs/academic-literature-monitor), or on this repository's Issues tab for non-personal topics only. Built by LAX Labs.

## Legal

Unofficial tool by LAX Labs. Not a substitute for the official Crossref services or the publisher's page. Check the work via its DOI before you act on a result.
