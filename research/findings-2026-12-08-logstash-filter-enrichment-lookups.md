---
measured_utc: 2026-12-08T17:13:19Z
host: hermes-researcher
topic: logstash-filter-enrichment-lookups
doc_type: Finding
---

# Logstash filters that enrich or look up from a database, flat file, HTTP service, or Elasticsearch — quoted from plugin pages

Fetched directly from elastic.co on 2026-12-08 (no Firecrawl). Every plugin page carries the same availability banner in its embedded data: "Generally available" with lifecycle text "This functionality is generally available and ready for production usage." No numeric Logstash/plugin version and no page date are stated on the pages as fetched; plugin-specific version notes are quoted where the page states them. The filter index page (below) likewise states "Generally available" and no numeric version or date.

Filter index. Heading: "Filter plugins". URL: https://www.elastic.co/docs/reference/logstash/plugins/filter-plugins. Purpose sentence: "A filter plugin performs intermediary processing on an event." The index Description cells that name enrichment/lookup/external integration, exactly as stated:

- jdbc_streaming — "Enrich events with your database data" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-jdbc_streaming
- dns — "Performs a standard or reverse DNS lookup" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-dns
- elasticsearch — "Copies fields from previous log events in Elasticsearch to current events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-elasticsearch
- http — "Provides integration with external web services/REST APIs" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-http
- geoip — "Adds geographical information about an IP address" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-geoip
- translate — "Replaces field contents based on a hash or YAML file" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-translate
- memcached — "Provides integration with external data in Memcached" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-memcached
- threats_classifier — "Enriches security logs with information about the attacker's intent" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-threats_classifier
- wurfl_device_detection — "Enriches logs with device information such as brand, model, OS" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-wurfl_device_detection

No other filter index row uses enrich, lookup, external, database, or file wording. The index also names a Logstash guide section "Enriching Data with Lookups" in its navigation. The catalog Finding findings-2026-12-08-otel-101-qset-g-catalog (2026-12-08) lists these index rows but does not quote the plugin pages; this Finding quotes the plugin pages.

## 1. jdbc_streaming — database (JDBC/SQL)

Heading: "Jdbc_streaming filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-jdbc_streaming. Version/date: "Generally available" banner as above; no numeric version or page date stated on the page as fetched.

What is copied onto the event: "This filter executes a SQL query and stores the result set in the field specified as target." and "It will cache the results locally in an LRU cache with expiry." and "For example, you can load a row based on an id in the event." The target option: "target This is a required setting. Value type is string There is no default value for this setting. Define the target field to store the extracted result(s). Field is overwritten if exists."

Stated limits: database access is via JDBC: "jdbc_connection_string This is a required setting." "jdbc_driver_class This is a required setting." "JDBC driver class to load, for example "oracle.jdbc.OracleDriver" or "org.apache.derby.jdbc.ClientDriver"". The SQL statement is required: "statement" is listed as Required Yes in the configuration table, and "Statement to execute. To use parameters, use named parameter syntax, for example "SELECT * FROM MYTABLE WHERE ID = :id"." Cache limits: "cache_expiration Value type is number Default value is 5.0 The minimum number of seconds any entry should remain in the cache." "cache_size" default 500 entries: "The maximum number of cache entries that will be stored. Defaults to 500 entries. The least recently used entry will be evicted." Missing-key behavior: "default_hash Value type is hash Default value is {} Define a default object to use when lookup fails to return a matching row. Ensure that the key names of this object match the columns from the statement." "tag_on_default_use Value type is array Default value is ["_jdbcstreamingdefaultsused"] Append values to the tags field if no record was found and default values were used." "tag_on_failure Value type is array Default value is ["_jdbcstreamingfailure"] Append values to the tags field if sql error occurred." Transient-error note: "If there are transient jdbc errors, the cache will store empty results for a given parameter set and bypass the jbdc lookup." Prepared statements: "use_prepared_statements Value type is boolean Default value is false When set to true, enables prepare statement usage" and the statement or statement_path setting "still holds the SQL statement but to use bind variables you must use the ? character as a placeholder in the exact order found in the prepared_statement_bind_values array."

## 2. translate — hash or flat file (YAML, JSON, CSV)

Heading: "Translate filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-translate. Version/date: "Generally available" banner as above; no numeric version or page date stated on the page as fetched.

What is copied onto the event: "A general search and replace tool that uses a configured hash and/or a file to determine replacement values." "Currently supported are YAML, JSON, and CSV files. Each dictionary item is a key value pair." "Operationally, for each event, the value from the source setting is tested against the dictionary and if it matches exactly (or matches a regex when regex configuration item has been enabled), the matched value is put in the target field, but on no match the fallback setting string is used instead."

Stated limits: the two dictionary methods may not be combined: "The dictionary configuration item can contain a hash representing the mapping. An external file (readable by logstash) may be specified in the dictionary_path configuration item. These two methods may not be used in conjunction; it will produce an error." File format limit is YAML, JSON, and CSV only, as quoted above. Missing-key behavior is the fallback string: "on no match the fallback setting string is used instead." Reload/size: "File based dictionaries are loaded in a separate thread using a scheduler. If you set a refresh_interval of 300 seconds (5 minutes) or less then the modified time of the file is checked before reloading. Very large dictionaries are supported, internally tested at 100 000 key/values". CSV note: "When using a CSV dictionary, multiple values in the translation must be extracted with another filter e.g. Dissect or KV. Note that the fallback is a string so on no match the fallback setting needs to formatted so that a filter can extract the multiple values to the correct fields." iterate_on helps with arrays: "Occasionally, people find that they have a field with a variable sized array of values or objects that need some enrichment. The iterate_on setting helps in these cases."

## 3. elasticsearch — Elasticsearch lookup

Heading: "Elasticsearch filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-elasticsearch. Version/date: "Generally available" banner as above; plugin version note: "As of version 4.0.0 of this plugin, a number of previously deprecated settings related to SSL have been removed." No page date stated on the page as fetched.

What is copied onto the event: "Search Elasticsearch for a previous log event and copy some fields from it into the current event." The copied-field mappings: "aggregation_fields Value type is hash Default value is {} ... A mapping of aggregations to copy into the target of the current event." "docinfo_fields Value type is hash Default value is {} ... A mapping of docinfo ( _source ) fields to copy into the target of the current event." And target: "target Value type is string There is no default value for this setting. Define the target field for placing the result data. If this setting is omitted, the target will be the root (top level) of the event."

Stated limits: query shape is DSL or ES|QL, and they are mutually exclusive in effect: "query Value type is string There is no default value for this setting. The query to be executed. The accepted query shape is DSL query string or ES|QL." "query_type Value can be dsl or esql Default value is dsl Defines the query shape. When dsl, the query shape must be valid Elasticsearch JSON-style string. When esql, the query shape must be a valid ES|QL string and index, query_template and sort parameters are not allowed." "query_template Value type is string There is no default value for this setting. File path to elasticsearch query in DSL format." "result_size Value type is number Default value is 1 How many results to return" "retry_on_failure Value type is number Default value is 0 (retries disabled) How many times to retry an individual failed request." Missing-key behavior: "tag_on_failure ... Default value is ["_elasticsearch_lookup_failure"] Tags the event on failure to look up previous log event information. This can be used in later analysis." ES|QL requirement note: "To use ES|QL, this plugin needs to be installed in Logstash 8.17.4 or newer, and must be connected to Elasticsearch 8.11 or newer."

## 4. http — HTTP service / REST API

Heading: "HTTP filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-http. Version/date: "Generally available" banner as above; plugin version note: "As of version 2.0.0 of this plugin, a number of previously deprecated settings related to SSL have been removed." No page date stated on the page as fetched.

What is copied onto the event: "The HTTP filter provides integration with external web services/REST APIs." The response body and headers are placed on the event in configured target fields: "target_body Value type is hash Default value depends on whether ecs_compatibility is enabled: ECS Compatibility disabled: "[body]" ECS Compatibility enabled: no default value, needs to be specified explicitly Define the target field for placing the body of the HTTP response." "target_headers Value type is hash Default value depends on whether ecs_compatibility is enabled: ECS Compatibility disabled: "[headers]" ECS Compatibility enabled: "[@metadata][filter][http][response][headers]" Define the target field for placing the headers of the HTTP response." ECS note: "When targeting an ECS version, headers are set as @metadata and the target_body is a required option."

Stated limits: "url Value type is string There is no default value The URL to send the request to. The value can be fetched from event fields." "verb Value type can be either "GET", "HEAD", "PATCH", "DELETE", "POST", "PUT" Default value is "GET" The verb to be used for the HTTP request." "body_format Value type can be either "json" or "text" Default value is "text" If set to "json" and the body is a type of array or hash, the body will be serialized as JSON. Otherwise it is sent as is." Retry limit: "automatic_retries Value type is number Default value is 1 How many times should the client retry a failing URL."

## 5. geoip — flat MaxMind database file

Heading: "Geoip filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-geoip. Version/date: "Generally available" banner as above; no numeric version or page date stated on the page as fetched.

What is copied onto the event: "The GeoIP filter adds information about the geographical location of IP addresses, based on data from the MaxMind GeoLite2 databases." "fields Value type is array There is no default value for this setting. An array of geoip fields to be included in the event. Possible fields depend on the database type. By default, all geoip fields from the relevant database are included in the event." "target ... Default value depends on whether ecs_compatibility is enabled: ECS Compatibility disabled: geoip ECS Compatibility enabled: If source is an ip sub-field, eg. [client][ip], target will automatically set to the parent field, in this example client, otherwise, target is a required setting".

Stated limits: database is a local file: "database Value type is path If not specified, the database defaults to the GeoLite2 City database that ships with Logstash. The path to MaxMind's database file that Logstash should use. The default database is GeoLite2-City. This plugin supports several free databases (GeoLite2-City, GeoLite2-Country, GeoLite2-ASN) and a selection of commercially-licensed databases (GeoIP2-City, GeoIP2-ISP, GeoIP2-Country, GeoIP2-Domain, GeoIP2-Enterprise, GeoIP2-Anonymous-IP)." "This plugin is bundled with GeoLite2 City database out of the box." "default_database_type ... The only acceptable values are City and ASN" "cache_size Value type is number Default value is 1000 GeoIP lookup is surprisingly expensive." Missing-key behavior: "tag_on_failure Value type is array Default value is ["_geoip_lookup_failure"] Tags the event on failure to look up geo information. This can be used in later analysis." Source note: "If this field is an array, only the first value will be used." (for the source field containing the IP address or hostname).

## 6. dns — DNS lookup

Heading: "Dns filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-dns. Version/date: "Generally available" banner as above; no numeric version or page date stated on the page as fetched.

What is copied onto the event: "The DNS filter performs a lookup (either an A record/CNAME record lookup or a reverse lookup at the PTR record) on records specified under the reverse arrays or respectively under the resolve arrays." "action Value can be any of: append, replace Default value is "append" Determine what action to do: append or replace the values in the fields specified under reverse and resolve." "resolve Value type is array There is no default value for this setting. Forward resolve one or more fields." "reverse Value type is array There is no default value for this setting. Reverse resolve one or more fields."

Stated limits: throughput limit: "This filter, like all filters, only processes 1 event at a time, so the use of this plugin can significantly slow down your pipeline's throughput if you have a high latency network. By way of example, if each DNS lookup takes 2 milliseconds, the maximum throughput you can achieve with a single filter worker is 500 events per second (1000 milliseconds / 2 milliseconds)." Timeout and missing-key behavior: "timeout Value type is number Default value is 0.5 resolv calls will be wrapped in a timeout instance" "tag_on_timeout Value type is array Defaults to ["_dnstimeout"]. Add tag(s) on DNS lookup time out." Cache limits: "failed_cache_size Value type is number Default value is 0 (cache disabled) cache size for failed requests" "failed_cache_ttl Value type is number Default value is 5 how long to cache failed requests (in seco..." (truncated exactly as fetched). Resolver options present: hostsfile, max_retries, nameserver, hit_cache_size, hit_cache_ttl, timeout, tag_on_timeout.

## 7. memcached — external key/value lookup (index names it as external integration)

Heading: "Memcached filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-memcached. Version/date: "Generally available" banner as above; no numeric version or page date stated on the page as fetched.

What is copied onto the event: "The Memcached filter provides integration with external data in Memcached. It currently provides the following facilities: get: get values for one or more memcached keys and inject them into the event at the provided paths set: set values from the event to the corresponding memcached keys" "This plugin enables key/value lookup enrichment against a Memcached object caching system. You can use this plugin to query for a value, and set it if not found."

Stated limits: "hosts Value type is array Default value is localhost The hosts parameter accepts an array of addresses corresponding to memcached instances." Options present in the table: hosts, namespace, get, set, tag_on_failure, ttl. This filter is both a lookup (get) and a write-back (set), not a read-only enrichment.

## 8. threats_classifier — enrichment, third-party (index names it as enriches)

Heading: "Threats_classifier filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-threats_classifier. Version/date: "Generally available" banner as above; no numeric version or page date stated on the page as fetched.

What is copied onto the event: "This plugin uses the cyber-kill-chain and MITRE representation language to enrich security logs with information about the attacker's intent — what the attacker is trying to achieve, who they are targeting, and how they plan to carry out the attack."

Stated limits: "Documentation Documentation for the filter-threats_classifier plugin is maintained by the creators." "Getting Help This is a third-party plugin. For bugs or feature requests, open an issue in the plugins-filters-threats_classifier Github repo." The plugin page states no configuration options, database type, or missing-key behavior; it is a stub pointing to the creator's documentation.

## 9. wurfl_device_detection — enrichment, third-party (index names it as enriches)

Heading: "Wurfl_device_detection filter plugin". URL: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-wurfl_device_detection. Version/date: "Generally available" banner as above; no numeric version or page date stated on the page as fetched.

What is copied onto the event: "This plugin uses WURFL Microservice by ScientiaMobile to enrich logs with device information, such as brand and model name, OS name and version, and so forth."

Stated limits: "Documentation Documentation for the filter-wurfl_device_detection plugin is maintained by the creators: README.md plugin documentation" "Getting Help This is a third-party plugin. For bugs or feature requests, open an issue in the plugins-filters-wurfl_device_detection Github repo." The plugin page states no configuration options, database type, or missing-key behavior; it is a stub pointing to the creator's README.

## Not qualifying on the plugin pages as fetched

- csv — "The CSV filter takes an event field containing CSV data, parses it, and stores it as individual fields with optionally-specified field names. This filter can parse data with any separator, not just commas." It parses CSV already on the event; it does not look up an external CSV file, so it is not counted as a lookup/enrichment filter here.
- elastic_integration — "Use this filter to process Elastic integrations powered by Elasticsearch Ingest Node in Logstash." and "Use of this plugin requires an active Elastic Enterprise subscription." It delegates to an Elasticsearch ingest pipeline rather than performing its own database/file/HTTP lookup, so it is not counted above.
- cidr — index row "Checks IP addresses against a list of network blocks" was not fetched on the plugin page in this run; no plugin-page quote is claimed for it.

## Gaps

- No numeric Logstash version or page date is stated on any fetched page; only the "Generally available" lifecycle banner and the plugin version notes quoted above (elasticsearch 4.0.0, http 2.0.0) pin freshness. Fetch date 2026-12-08 is the measurement date.
- One dns truncation ("failed_cache_ttl ... (in seco...") is reproduced exactly as fetched rather than completed.
- cidr plugin page not fetched; not claimed.
