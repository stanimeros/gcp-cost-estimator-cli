# gcp-cost-estimator-cli

What could each of my Google Cloud projects cost me if something runs away?

One shell script that goes through every billing-enabled GCP project you can access and lists its billable services,
their quotas and SKUs, and how many quota units a daily budget you pick would buy. Free to run: it only reads metadata.

## Run it

```bash
./gcloud-quota-billing-report.sh          # asks for a daily budget in USD (default 10)
BUDGET_DAILY=50 ./gcloud-quota-billing-report.sh --full   # no prompt; --full also shows "safe to ignore" services
```

Needs `gcloud` (logged in), `jq`, `curl` and `bc`. The `gcloud beta` component is installed for you if it's missing.
On each project you need read access to services, quotas and billing (e.g. the `cloud-billing.readonly` role).

## What you get

One table per project in the terminal, and the same in `billing-report.md`:

| Service | Quota name | SKU(s) | Current quota | Quota per $X/day |
|---|---|---|---|---|
| `<service>.googleapis.com` | quota name and interval | billing SKUs | value or `unlimited` | units your budget buys |

- Sorted by cost, most expensive first.
- Rows where your budget buys more than the quota allows are hidden, since the quota is already the limit.
- **N/A** means it can't be estimated: the quota and SKU units differ, it's a rate limit, or there's no price.

Billing catalog and quota data are cached in `.cache/`. Delete it to refetch, or set `CACHE_DIR` to move it.

## License

MIT
