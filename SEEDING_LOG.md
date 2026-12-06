# Historical data seeding log

A record of every time historical (replayed) events were loaded into the Sales AWS pipeline for this model, and of the model runs that processed them. Add an entry for each new seed.

Source: `SNOWPLOW_SALES_AWS_PROD1_DB.ATOMIC.EVENTS`. Output: `SE_DEMO_DB.DBT_SALES_AWS_DAILY_QUERY_*`. Times are UTC.

## How to seed (read this first)

1. **Change this repo, not the copy.** Console runs this project (repo root, `main`). `dje96/duncan_sales_aws_dbt` `daily-query/unified/` is a copy: changing it doesn't change Console's runs.
2. **Before the seed starts**, add any new `app_id` to `snowplow__app_id` in both package blocks of `dbt_project.yml`, merge, and check that the next Console run uses the new commit.
3. **Work out the lookback.** Unified picks events up by `collector_tstamp`. Each run starts at the last processed collector time minus `snowplow__lookback_window_hours` (6 by default). The event times in the replay don't matter. If a run on the old config ran after the seed started, the seed's earliest collector time may now be before that window. Run once with a longer lookback, enough to reach back to the seed's first collector time:
   ```bash
   dbt run --vars '{snowplow__lookback_window_hours: 48}'
   ```
   A full refresh isn't needed.
4. **Late filter:** Unified drops events whose `dvce_sent_tstamp` is more than `snowplow__days_late_allowed` (3) days after `dvce_created_tstamp`. A replay must set both times close together, as the seed below did.
5. **Check:** compare page views and sessions per `app_id` between atomic and `SNOWPLOW_UNIFIED_VIEWS` / `SNOWPLOW_UNIFIED_SESSIONS` (queries at the end).
6. **Signals:** replayed events carry past timestamps, so they never appear in Signals' live windows (the app's Real time views). Only the batch views show them.

## Seed 1: `daily_query_content_app`, 2026-12-05

The Content Analytics app's synthetic Daily Query traffic, replayed from history.

### Batches loaded

| # | Collected (UTC) | Events | Event time range | Notes |
|---|---|---|---|---|
| 1a | 2026-12-05 19:27 (one minute) | 420 | 2026-03-01 to 2026-03-04 | Test batch |
| 1b | 2026-12-05 22:18 to 2026-12-06 00:22 | 2,331,977 | 2026-03-01 to 2026-12-04 | Full replay, about 1M events an hour |
| **Total** | | **2,332,397** | **2026-03-01 05:00 to 2026-12-04 23:55 (279 days)** | |

Totals in atomic:
- 164,556 page views;
- 45,938 sessions, every one with at least one page view;
- 5,959 users (`domain_userid`);
- 0 events fail the late filter.

Event mix: page_ping 1,714,651 · ad_interaction 248,498 · page_view 164,556 · article_interaction 123,665 · consent_preferences 29,707 · cmp_visible 28,318 · login 3,904 · percent_progress_event 3,836 · search_performed 3,365 · play_event 3,210 · pause_event 2,971 · message_sent 1,960 · message_received 1,960 · subscription_workflow 1,557 · end_event 239.

Entities used: article `com.demo.media/article` 1-0-2 (adds `published_date`) and `io.snowplow.content_analytics/publication` 1-0-0.

### Model runs

`model_tstamp` is when the run built the views table.

| Run (`model_tstamp`) | Config | Seed processed? | What happened |
|---|---|---|---|
| 2026-12-05 09:01 | Before the change | n/a | Last run before the seed. |
| 2026-12-06 03:05 | Old config (`2c6dee1`) | No | The change had been merged to the copy (`duncan_sales_aws_dbt` PR #1, 03:02), which Console doesn't run. The app_id filter excluded the seed, and the last processed collector time moved to 2026-12-06 03:02:45, past the seed's start minus 6 h. |
| 2026-12-06 16:58 | Old config (`2c6dee1`), lookback 24 h | No | Same cause. The run's lookback reached the seed, but the app_id filter still excluded it. |
| 2026-12-06 17:07 | **`1eb4255`** (PR #1 here, merged 17:01), longer lookback | **Yes** | Added `daily_query_content_app` and the `article_published_date` / `publication_id` columns. Lookback as recommended in PR #1 (48 h); the value isn't recorded anywhere I can read. |

### Result (after the 17:07 run)

| | Atomic | Modelled | Match |
|---|---|---|---|
| Page views → `SNOWPLOW_UNIFIED_VIEWS` | 164,556 | 164,556 | ✅ |
| Sessions → `SNOWPLOW_UNIFIED_SESSIONS` | 45,938 | 45,938 | ✅ |
| View dates | 2026-03-01 to 2026-12-04 | 2026-03-01 to 2026-12-04 | ✅ |

New columns on the seed's views:
- `article_id`, `article_image_url` and `article_published_date` are filled on 123,665 views (all article page views);
- `publication_id` is filled on all 164,556.

Rows from the older app IDs leave them mostly null; those events didn't send the fields.

### Check queries

```sql
-- atomic
select count_if(event_name = 'page_view') page_views, count(distinct domain_sessionid) sessions
from SNOWPLOW_SALES_AWS_PROD1_DB.ATOMIC.EVENTS
where app_id = '<app_id>' and collector_tstamp >= '<seed start>';

-- modelled
select app_id, count(*) views, max(model_tstamp) last_run, min(derived_tstamp)::date first_day, max(derived_tstamp)::date last_day
from SE_DEMO_DB.DBT_SALES_AWS_DAILY_QUERY_DERIVED.SNOWPLOW_UNIFIED_VIEWS group by 1;
select app_id, count(*) sessions
from SE_DEMO_DB.DBT_SALES_AWS_DAILY_QUERY_DERIVED.SNOWPLOW_UNIFIED_SESSIONS group by 1;
```
