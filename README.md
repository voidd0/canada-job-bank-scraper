# Canada Job Bank Scraper: export to CSV or JSON with Python, Node.js or curl

Scrape Canada jobbank listings from jobbank.gc.ca by keyword and location: job title, employer, city and province, salary range, posting date, remote status, direct apply flag, and posting source.

This repository has ready scripts for the [Canada Job Bank Scraper: Jobs, Salaries and NOC Codes](https://apify.com/v0iddo/jobbank) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/jobbank), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "keywords": [
    "software developer",
    "nurse"
  ],
  "location": "",
  "maxPages": 1,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `keywords` | array | One or more job titles or search terms for jobbank.gc.ca, such as 'software developer' or 'registered nurse'. |
| `location` | string | City, province, or territory to filter results, such as 'Toronto' or 'British Columbia'. |
| `maxPages` | integer | How many result pages to read per keyword. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "jobId": "50921564",
  "title": "software developer",
  "employer": "T-Soft Consulting Inc",
  "location": "Etobicoke (ON)",
  "salaryMin": 49,
  "salaryMax": null,
  "salaryUnit": "hourly",
  "postingDate": "December 14, 2026",
  "remote": "On site",
  "directApply": true,
  "source": "Job Bank",
  "jobUrl": "https://www.jobbank.gc.ca/jobsearch/jobposting/50921564",
  "keyword": "software developer"
}
```

Fields: `jobId`, `title`, `employer`, `location`, `salaryMin`, `salaryMax`, `salaryUnit`, `postingDate`, `remote`, `directApply`, `source`, `jobUrl`, `keyword`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/jobbank').call({"keywords": ["software developer", "nurse"], "location": "", "maxPages": 1, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~jobbank/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keywords": ["software developer", "nurse"], "location": "", "maxPages": 1, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.70 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
