---
measured_utc: 2026-12-08T18:10:48Z
host: researcher
topic: logstash-jdbc-static
doc_type: Finding
---

# Logstash jdbc_static filter — quoted purpose and lookup behaviour (official docs, fetched 2026-12-08)

Yes. The current official jdbc_static filter page says the filter looks up and enriches events from a database. All quotes below were fetched directly from elastic.co on 2026-12-08 (no Firecrawl), from the two URLs in the brief, and are reproduced verbatim. Nothing was inferred and nothing was compared to the Collector.

## Purpose sentence

Heading: `Jdbc_static filter plugin`
URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-jdbc_static
Version/date the page states: the page states a component line "A component of the jdbc integration plugin" with "Integration version: v5.6.6" and "Released on: 2026-08-27", and an availability badge "Generally available" (lifecycle-name "GA"). No Logstash numeric version and no page last-modified date are stated on the page as fetched.

Purpose sentence, verbatim: "This filter enriches events with data pre-loaded from a remote database."

The page goes on to say, verbatim: "This filter is best suited for enriching events with reference data that is static or does not change very often, such as environments, users, and products."

## Source type

The page names the source type in the purpose sentence above: "a remote database." It describes the mechanism, verbatim: "This filter works by fetching data from a remote database, caching it in a local, in-memory Apache Derby database, and using lookups to enrich events with data cached in the local database."

It also says, verbatim: "You can set up the filter to load the remote data once (for static data), or you can schedule remote loading to run periodically (for data that needs to be refreshed)."

The three defined sections are named on the page, verbatim: "To define the filter, you specify three main sections: local_db_objects, loaders, and lookups."

## What is copied onto the event

The page's lookups section says, verbatim: "Perform lookup queries on the local database to enrich the events." "Define as many lookups as needed to enrich the event from all lookup tables in one pass." "Ideally the SQL statement should only return one row." "Any rows are converted to Hash objects and are stored in a target field that is an Array."

The loaders section says, verbatim: "loaders Query the external database to fetch the dataset that will be cached locally." "Define as many loaders as needed to fetch the remote data."

The local_db_objects section says, verbatim: "Define the columns, types, and indexes used to build the local database structure." "The column names and types should match the external database."

## Filter index Description cell

The filter index was fetched at https://www.elastic.co/docs/reference/logstash/plugins/filter-plugins. Its Description column in the page table does NOT contain a jdbc_static row as fetched. The jdbc-related row in that table is jdbc_streaming only, whose Description cell reads exactly: "Enrich events with your database data" (link https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-jdbc_streaming). No Description cell for jdbc_static exists on the index as fetched, so no jdbc_static wording is quoted from the index.

## Gaps

- No numeric Logstash version or page last-modified date is stated on either page as fetched; only the jdbc integration version (v5.6.6, released 2026-08-27) and the "Generally available" badge are stated.
- The jdbc_static page was compared only to the filter index as fetched; no other Elastic page was fetched for this Finding.
