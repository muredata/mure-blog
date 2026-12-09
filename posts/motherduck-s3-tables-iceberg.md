---
title: "MotherDuck with Amazon S3 Tables and Apache Iceberg"
date: "2026-12-09"
description: "MotherDuck querying and writing Iceberg tables in Amazon S3 Tables, with the same tables read from a laptop and the browser."
category: "Engineering"
author: "Mure Team, Luka Lovosevic"
cover_tone: "lilac-butter"
published: true
---

In our [last post](/duckdb-on-aws), we ran DuckDB on AWS Fargate against Iceberg tables in Amazon S3 Tables. This time the engine is [MotherDuck](https://motherduck.com/), and the tables stay in S3.

We use the demo that Luka Lovosevic from MotherDuck built for his talk "One Prompt, One Lakehouse" at [Mure Forward: DuckDB + Apache Iceberg](https://luma.com/b18mbzst). Check out the code on [GitHub](https://github.com/lukalovosevic/one-prompt-one-lakehouse). 

*Note: Luka ran it in us-east-1, we rebuilt it in eu-central-1 (Frankfurt). The numbers below are from our run, with his for comparison.*

## Setup

- **Data**: Hacker News, 50.8 million items from 2006 to December 2026, landed as Iceberg tables in an S3 table bucket.
- **Engine**: MotherDuck, attached to the table bucket as an Iceberg database.
- **Enrichment**: story titles classified into 10 topics with MotherDuck's `prompt_jev()` function.
- **Serving**: a MotherDuck Dive (a React dashboard) that runs its queries in MotherDuck or in the browser with DuckDB-Wasm.
- **Built by an agent**: Claude Code with the MotherDuck MCP server and the AWS CLI.
- **Versions**: DuckDB 2.0.1 on the laptop and in MotherDuck (Standard Duckling, eu-central-1).

![MotherDuck and Amazon S3 Tables demo architecture](../images/mure-6-0.png)

## Connecting MotherDuck to S3 Tables

Two statements: a secret and a database.

```sql
CREATE SECRET s3t IN MOTHERDUCK (TYPE S3, KEY_ID '…', SECRET '…', REGION 'eu-central-1');

CREATE DATABASE lakehouse (
    TYPE ICEBERG,
    endpoint_type 's3_tables',
    warehouse 'arn:aws:s3tables:eu-central-1:<account>:bucket/<bucket>',
    "secret" s3t,
    default_schema 'hn'
);
```

`CREATE DATABASE … TYPE ICEBERG` copies nothing. It registers the catalog, and `DROP DATABASE` only removes the registration.

The secret is an access key for an IAM user scoped to the demo buckets, not a role. MotherDuck Flights (scheduled Python jobs) and Dives run without you, so they need a credential that outlives an SSO session.

## Landing and enriching the data

- **Load**: the raw Parquet files are staged in S3, then one `CREATE TABLE AS` in MotherDuck writes the 41.8 million rows to Iceberg.
- **Keep it fresh**: newer items are appended in batches of 500,000 ids. Each batch is one Iceberg commit, so a stopped run leaves no gaps or duplicates. Luka used MotherDuck's public `hacker_news` share. We used the [`adhikasp/hackernews`](https://huggingface.co/datasets/adhikasp/hackernews) dataset on Hugging Face.
- **Enrich**: a Flight classifies titles with 20+ points using `prompt_jev()` and rebuilds two small serving tables for the Dive. It only classifies titles it hasn't seen, so the AI cost follows the new rows.

Every result is written back to Iceberg, so DuckDB on the laptop reads the enriched tables too.

## Same tables, three places

The demo queries the same Iceberg tables from plain DuckDB on a laptop, from MotherDuck, and from DuckDB-Wasm in a Dive. Our laptop was in Spain, Luka's in Croatia. MotherDuck ran in Frankfurt for us and in us-east-1 for him.

| Query | Laptop (DuckDB) | MotherDuck | Browser (DuckDB-Wasm) |
|---|---|---|---|
| Full scan with `ILIKE` on 50.8M rows | 317 s (Luka: 572 s) | 5.3 s (Luka: 28 s) | not copied |
| Dive panel on a 65K-row table | 0.71 s first, 0.09 s repeat (Luka: 2.4 s, 0.17 s) | 0.40 s first, 0.12 s repeat (Luka: 0.34 s) | 0.10 to 0.12 s |

The laptop and MotherDuck columns were timed with the DuckDB CLI on the laptop, and the browser column by clicking in the Dive hosted in MotherDuck.

Browser mode first copies the serving tables (85K rows) into the tab, which took 3.5 seconds, and that copy is a snapshot: a new Iceberg commit means copying again.

The repo also has a local harness to run the Dive outside the MotherDuck app. Its pinned `@motherduck/wasm-client` 0.8.1 now fails on every panel against Iceberg tables (`Binder Error: Referenced column "d" not found`). Version 1.5.6 works, but browser clicks took about 0.5 s there.

![The Dive in MotherDuck: Hacker News stories per month by topic since 2015, with each panel's latency](../images/mure-6-1.png)

## Dual execution on Iceberg

DuckDB on the laptop can attach MotherDuck (`ATTACH 'md:'`) and mix local and MotherDuck tables in one query. DuckDB splits the work between the two. In our queries, the Iceberg scan ran in MotherDuck.

We looked up the items of 3 users in the 50.8M-row `items` table, three ways, one after the other:

- 3-row local table joined to `items`: 36 s (Luka: 32).
- `WHERE "by" IN (...)`: 0.75 s.
- 3-row table in MotherDuck joined to `items`: 0.57 s.

Luka's README shows why the first is slow: all `by` values are downloaded to the laptop for the join (`EXPLAIN ANALYZE`, DuckDB 1.5.6). The other two ran with the `by` column cached; cold, Luka measured 1.3 and 4.3 s.

## Try it

You need an AWS account, a MotherDuck account, and the AWS CLI and DuckDB CLI locally:

```bash
git clone https://github.com/lukalovosevic/one-prompt-one-lakehouse.git
cd one-prompt-one-lakehouse
scripts/00_download_hn_raw.sh                         # about 11 GB of Parquet
AWS_PROFILE=… scripts/01_aws_s3tables_setup.sh        # table bucket and raw bucket
AWS_PROFILE=… scripts/01b_aws_iam_user.sh             # scoped IAM user
scripts/02_motherduck_connect.sh                      # secret and Iceberg database
scripts/03_load_hn_to_iceberg.sh                      # loads items into Iceberg
```

The rest (append, Flights, Dive) is in the [README](https://github.com/lukalovosevic/one-prompt-one-lakehouse#build-it-from-scratch). If you already have a table bucket and an access key that can read it, [`sql/00_quickstart.sql`](https://github.com/lukalovosevic/one-prompt-one-lakehouse/blob/main/sql/00_quickstart.sql) has the three statements to query it: a secret, a database and a query.

## Additional notes

This is a demo. Some considerations:

- **"One prompt" is a reconstruction.** The real build took several Claude Code sessions. We followed the README instead of running the repo's prompt.
- **We skipped the resize Flight.** The repo has a second Flight, `duckling-resize`, that lets the Dive change the size of the MotherDuck instance (the Duckling) live. We didn't set it up, and it doesn't affect the numbers above.
- **Iceberg writes in MotherDuck have limits.** There is no `CREATE OR REPLACE`, so rebuilds are `DROP` then `CREATE`.
- **No performance testing.** The numbers above are from one run or a few clicks, not a benchmark.
