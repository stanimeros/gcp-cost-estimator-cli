# GCP Quota & Billing Report

What could each of my Google Cloud projects cost me if something runs away? This shell script uses the gcloud CLI and
the Cloud Billing API to list the **enabled billable services** in every billing-enabled project, with their quotas,
SKUs, and how many quota units a daily budget you choose buys. It writes the result to the terminal and to
`billing-report.md`.

## Requirements

- **gcloud CLI** – installed and authenticated (`gcloud auth login`)
- **gcloud beta component** – for quota data; auto-installed by the script if missing (`gcloud components install beta`)
- **jq** – for JSON parsing (`brew install jq`)
- **curl** and **bc** – standard on macOS, used for billing API calls and arithmetic
- **IAM permissions** on each project:
  - `serviceusage.services.list` – to list enabled APIs
  - `serviceusage.quotas.get` – to read quota values (`gcloud beta quotas`)
  - `billing.resourceAssociations.list` – to check if billing is enabled (`cloud-billing.readonly` role)

## Usage

```bash
./gcloud-quota-billing-report.sh [--full]
```

- `--full` – Include "safe to ignore" services (default: hide them)
- When run, the script prompts for a **target daily budget (USD)** (default: 10). Set `BUDGET_DAILY=50` to skip the prompt.

The script automatically:
1. Lists all accessible GCP projects (`gcloud projects list`)
2. Skips projects without billing enabled
3. Processes each billing-enabled project and outputs one table per project

## Output

- **Terminal**: One table per project, sorted by Quota per $/day (most expensive first)
- **File** (`billing-report.md`): One markdown section per project, plus a total summary footer (overwrites each run)
- **Filtered**: Rows where your budget buys more than the current quota are hidden (quota is not the bottleneck)

## Report Structure

```
# GCP Quota & Billing Report
**Projects:** <billing-enabled project IDs>

## <project-id>
**Quotas** N, **Services** N, **SKUs** N
| Service | Quota name | SKU(s) | Current quota | Quota per $X/day |
...

---
**Total quotas** N, **Total services** N, **Total SKUs** N
```

## Columns

| Column | Description |
|--------|-------------|
| Service | GCP API service name (e.g. `bigquery.googleapis.com`) for console matching |
| Quota name | Quota display name, including interval when available (e.g. per day, per minute) |
| SKU(s) | Billing SKU descriptions for the service, truncated with ellipsis (…) after 80 chars |
| Current quota | Current quota value (or `unlimited` when applicable) |
| Quota per $X/day | How many quota units your target budget buys (from most expensive SKU), or **N/A** when not estimable |

## When Quota per $/day is N/A

The value is shown as **N/A** when:

- **Unit mismatch** – Quota unit (e.g. Requests) does not match SKU unit (e.g. Storage GiB)
- **Rate-limit quotas** – e.g. "Requests per minute" (cost model differs from consumption)
- **No pricing data** – SKU has zero or missing price

## Cache

Billing catalog (services + SKUs) and quota data are cached in `.cache/` (in the script folder). On subsequent runs, cached data is reused and `curl` / `gcloud beta quotas` calls are skipped. Only `gcloud projects list`, `gcloud beta billing projects describe`, and `gcloud services list` are called live each run.

To refetch: delete the cache folder (`rm -rf .cache/`).

- `CACHE_DIR=/custom/path` – use a different cache folder
- `BUDGET_DAILY=50` – target daily budget in USD (skips prompt)

## Execution Cost

**Free.** The Cloud Billing API is free for read operations (catalog, SKUs). gcloud quota commands use the Service Usage API, which does not charge for metadata reads.

## License

MIT
