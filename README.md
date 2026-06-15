# AMS Austria Job Scraper

Extract structured data from [jobs.ams.at](https://jobs.ams.at) — jobs.ams.at — Austria's official public employment portal ("alle jobs" by the AMS) with live job listings nationwide. Every record includes the legally-mandated salary, geo-coordinates, and full company details.

**[AMS Austria Job Scraper on Apify →](https://apify.com/blackfalcondata/ams-austria-job-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🗺️ federal state (bundesland), 🕒 posted within, ⏰ working time, and more.

**Multiple input modes** — full (all results) or incremental (new/changed only). Switch modes without re-scraping.

**Detail enrichment** — Fetch full job descriptions, structured metadata for each listing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 10.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from jobs.ams.at on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from jobs.ams.at.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "Softwareentwickler",
  "location": "Wien",
  "maxResults": 50,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Job title, skill, or company (e.g., 'Softwareentwickler', 'Pflege', 'SAP'). |
| `location` | string | — | City, postal code, or region (e.g., 'Wien', 'Graz', '5020'). Aliases like 'locations', 'city', or 'place' are also accepted. |
| `radiusKm` | integer | `0` | Include jobs within this many km around the Location. 0 = exact location only. Requires a Location. The portal's presets are 5, 10, 20, 50, 75, 100 km. |
| `maxResults` | integer | `25` | Maximum number of job listings to return. Set 0 for unlimited; use carefully because each emitted record is billable. A single search returns at most 10,000 results — narrow the query or location to go deeper. |
| `mode` | enum | `"full"` | Full mode returns all matching jobs. Incremental mode classifies records as NEW, UPDATED, UNCHANGED, REAPPEARED, or EXPIRED. The first run for a new search state has no baseline and may emit all matching jobs; later runs emit only changes unless emitUnchanged or emitExpired is enabled. |
| `includeDetails` | boolean | `true` | Include the full job description (text/HTML/Markdown) and mined contact info (emails, phones, links) for each listing. AMS returns these in the search response, so there is no extra fetch cost — turn this off only for a lighter record. |
| `bundesland` | enum | `""` | Pin results to an Austrian federal state. For best performance, combine with a Search Term. |
| `greenJobsOnly` | boolean | `false` | Only return listings the AMS flags as Green Jobs (occupations that help address climate change). |
| `postedWithin` | enum | `""` | Only jobs updated within this window. |
| `workingTime` | enum | `""` | Filter by full-time / part-time. |
| `employmentType` | enum | `""` | Filter by employment relationship. |
| `sortBy` | enum | `"relevance"` | Result ordering. Relevance is the portal default; date sorts newest-first. |
| `skipReposts` | boolean | `false` | Exclude listings detected as reposts of previously seen jobs. |
| `emitUnchanged` | boolean | `false` | In incremental mode, also emit jobs whose id and last-updated date have not changed since the previous run. |
| `emitExpired` | boolean | `false` | In incremental mode, emit EXPIRED records for previously seen jobs that no longer appear in the current matching result set. This requires scanning the full result set for the configured search. |
| `compact` | boolean | `false` | When true, each result is reduced to the most essential fields — referenceId, title, employer, location, region, publishedDate, contractType, isGreenJob, portalUrl — plus contentHash and changeType for change tracking. The heavy description field is omitted. Use this in AI-agent and MCP workflows where token budgets matter. |
| `descriptionMaxLength` | integer | `0` | Truncate the description field to this many characters, appending '...' if truncated. 0 means no truncation. Use in AI-agent workflows to control context window usage — 200–500 characters is usually enough for an LLM to classify or summarise a job. |
| `telegramToken` | string | — | Telegram bot token from @BotFather. Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID where alerts are sent (e.g. "-100123456789" for a private group, or "@yourchannel"). |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Get one from Server Settings → Integrations → Webhooks. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. Create at api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone number ID from Meta Business Manager (NOT the phone number itself — the numeric ID shown next to your business number). Free service-conversation messages within 24 hours of last user-initiated contact. |
| `whatsappAccessToken` | string | — | Meta Cloud API access token with `whatsapp_business_messaging` scope. Get a permanent token from a system user in Meta Business Manager. |
| `whatsappTo` | string | — | Recipient phone in E.164 format (e.g. +4366412345678). Recipient must have messaged your business number within the last 24 hours — outside that window, free-form text is rejected by Meta. |
| `webhookUrl` | string | — | Generic webhook URL that receives a JSON POST with the full job payload + run metadata. Universal escape hatch for n8n / Make / Zapier / your own backend. |
| `webhookHeaders` | object | — | Optional headers (e.g. {"Authorization": "Bearer xyz"}) sent with the webhook POST. |
| `notificationLimit` | integer | `5` | Maximum number of jobs included in each notification message (1–20). Excess jobs are still in the dataset; notifications get a summary line. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW / UPDATED / REAPPEARED jobs. Has no effect outside incremental mode. |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |

---

## Output fields

Every listing returns the same 47-field schema. Missing values are `null` — never omitted.

- `referenceId`
- `title`
- `employer`
- `occupation`
- `allOccupations`
- `location`
- `postalCode`
- `region`
- `country`
- `lat`
- `lng`
- `isFullTime`
- `isPartTime`
- `contractType`
- `salary`
- `salaryMin`
- `salaryMax`
- `salaryCurrency`
- `salaryType`
- `publishedDate`
- `modifiedDate`
- `requiredEducation`
- `portalUrl`
- `description`
- `descriptionHtml`
- `descriptionMarkdown`
- `employerDescription`
- `employerWebsite`
- `isGreenJob`
- `educationLevels`
- `jobSource`
- `geoBoundingBox`
- `minSalaryText`
- `salaryOverpayment`
- `availability`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `contentHash`
- `scrapedAt`
- `firstSeenAt`
- `lastSeenAt`
- `changeType`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "referenceId": "21946034",
  "title": "Softwareentwickler_in C#",
  "employer": "Cops Gesellschaft für angewandte Systemanalyse und Programmierung Ges.m.b.H",
  "occupation": "SoftwareentwicklerIn",
  "allOccupations": [
    "SoftwareentwicklerIn"
  ],
  "location": "Wien,Penzing",
  "postalCode": "1140",
  "region": "Wien",
  "country": "Österreich",
  "lat": 48.19853347600008,
  "lng": 16.27734509100003,
  "isFullTime": true
}
```

*Truncated — full records contain 47 fields. See Output fields for the complete schema.*

**[Try AMS Austria Job Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/ams-austria-job-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.01 |
| Result | $0.002 |

See the [actor on Apify](https://apify.com/blackfalcondata/ams-austria-job-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape jobs.ams.at?**
Use this actor on Apify to extract structured data from jobs.ams.at. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get jobs.ams.at data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape jobs.ams.at?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check jobs.ams.at's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [AMS Austria Job Scraper](https://apify.com/blackfalcondata/ams-austria-job-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 06*
