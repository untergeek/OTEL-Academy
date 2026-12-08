---
measured_utc: 2026-12-08T15:50:00Z
host: hermes-researcher
topic: otel-101-qset-g
doc_type: Finding
---
# Q-set G — Logstash filters and Beats processors, quoted catalog

Scope: Q-set G only from work-2026-12-08-otel-101-overlap-brief (2026-12-08). This Finding quotes catalogs only. It states no overlap claim.

## 1. Logstash filter plugin index

Heading: "Filter plugins"
URL: https://www.elastic.co/docs/reference/logstash/plugins/filter-plugins
Version/date stated on the page: the page frontmatter states "Elastic Stack: Generally available" and states no numeric version and no page date. Each row below was fetched on 2026-12-08.
Index purpose sentence: "A filter plugin performs intermediary processing on an event."

Each name and the Description cell exactly as the index states it:

- **age** — "Calculates the age of an event by subtracting the event timestamp from the current timestamp" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-age
- **aggregate** — "Aggregates information from several events originating with a single task" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-aggregate
- **alter** — "Performs general alterations to fields that the `mutate` filter does not handle" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-alter
- **bytes** — "Parses string representations of computer storage sizes, such as '123 MB' or '5.6gb', into their numeric value in bytes" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-bytes
- **cidr** — "Checks IP addresses against a list of network blocks" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-cidr
- **cipher** — "Applies or removes a cipher to an event" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-cipher
- **clone** — "Duplicates events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-clone
- **csv** — "Parses comma-separated value data into individual fields" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-csv
- **date** — "Parses dates from fields to use as the Logstash timestamp for an event" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-date
- **de_dot** — "Computationally expensive filter that removes dots from a field name" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-de_dot
- **dissect** — "Extracts unstructured event data into fields using delimiters" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-dissect
- **dns** — "Performs a standard or reverse DNS lookup" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-dns
- **drop** — "Drops all events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-drop
- **elapsed** — "Calculates the elapsed time between a pair of events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-elapsed
- **elastic_integration** — "Provides additional Logstash processing on data from Elastic integrations" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-elastic_integration
- **elasticsearch** — "Copies fields from previous log events in Elasticsearch to current events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-elasticsearch
- **environment** — "Stores environment variables as metadata sub-fields" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-environment
- **extractnumbers** — "Extracts numbers from a string" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-extractnumbers
- **fingerprint** — "Fingerprints fields by replacing values with a consistent hash" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-fingerprint
- **geoip** — "Adds geographical information about an IP address" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-geoip
- **grok** — "Parses unstructured event data into fields" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-grok
- **http** — "Provides integration with external web services/REST APIs" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-http
- **i18n** — "Removes special characters from a field" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-i18n
- **java_uuid** — "Generates a UUID and adds it to each processed event" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-java_uuid
- **jdbc_streaming** — "Enrich events with your database data" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-jdbc_streaming
- **json** — "Parses JSON events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-json
- **json_encode** — "Serializes a field to JSON" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-json_encode
- **kv** — "Parses key-value pairs" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-kv
- **memcached** — "Provides integration with external data in Memcached" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-memcached
- **metricize** — "Takes complex events containing a number of metrics and splits these up into multiple events, each holding a single metric" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-metricize
- **metrics** — "Aggregates metrics" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-metrics
- **mutate** — "Performs mutations on fields" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-mutate
- **prune** — "Prunes event data based on a list of fields to blacklist or whitelist" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-prune
- **range** — "Checks that specified fields stay within given size or length limits" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-range
- **ruby** — "Executes arbitrary Ruby code" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-ruby
- **sleep** — "Sleeps for a specified time span" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-sleep
- **split** — "Splits multi-line messages, strings, or arrays into distinct events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-split
- **syslog_pri** — "Parses the `PRI` (priority) field of a `syslog` message" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-syslog_pri
- **threats_classifier** — "Enriches security logs with information about the attacker’s intent" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-threats_classifier
- **throttle** — "Throttles the number of events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-throttle
- **tld** — "Replaces the contents of the default message field with whatever you specify in the configuration" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-tld
- **translate** — "Replaces field contents based on a hash or YAML file" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-translate
- **truncate** — "Truncates fields longer than a given length" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-truncate
- **urldecode** — "Decodes URL-encoded fields" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-urldecode
- **useragent** — "Parses user agent strings into fields" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-useragent
- **uuid** — "Adds a UUID to events" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-uuid
- **wurfl_device_detection** — "Enriches logs with device information such as brand, model, OS" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-wurfl_device_detection
- **xml** — "Parses XML into fields" — https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-xml

Count: 48 filter rows on the index as fetched.

## 2. Beats (Filebeat) processor reference

Heading: "Define processors"
URL: https://www.elastic.co/docs/reference/beats/filebeat/defining-processors
Version/date stated on the page: the page frontmatter states "Elastic Cloud Serverless: Generally available" and "Elastic Stack: Generally available" and states no numeric version and no page date. Each per-processor page was fetched on 2026-12-08.
Index purpose sentence: "You can use processors to filter and enhance data before sending it to the configured output."

Each name and the first purpose sentence on its linked processor page, quoted verbatim:

- **add_cloud_metadata** — "The `add_cloud_metadata` processor enriches each event with instance metadata from the machine’s hosting provider." — https://www.elastic.co/docs/reference/beats/filebeat/add-cloud-metadata
- **add_cloudfoundry_metadata** — "The `add_cloudfoundry_metadata` processor annotates each event with relevant metadata from Cloud Foundry applications." — https://www.elastic.co/docs/reference/beats/filebeat/add-cloudfoundry-metadata
- **add_docker_metadata** — "The `add_docker_metadata` processor annotates each event with relevant metadata from Docker containers." — https://www.elastic.co/docs/reference/beats/filebeat/add-docker-metadata
- **add_fields** — "The `add_fields` processor adds additional fields to the event." — https://www.elastic.co/docs/reference/beats/filebeat/add-fields
- **add_host_metadata** — "The `add_host_metadata` processor annotates each event with relevant metadata from the host machine." — https://www.elastic.co/docs/reference/beats/filebeat/add-host-metadata
- **add_id** — "The `add_id` processor generates a unique ID for an event." — https://www.elastic.co/docs/reference/beats/filebeat/add-id
- **add_kubernetes_metadata** — "The `add_kubernetes_metadata` processor annotates each event with relevant metadata based on which Kubernetes pod the event originated from." — https://www.elastic.co/docs/reference/beats/filebeat/add-kubernetes-metadata
- **add_labels** — "The `add_labels` processors adds a set of key-value pairs to an event." — https://www.elastic.co/docs/reference/beats/filebeat/add-labels
- **add_locale** — "The `add_locale` processor enriches each event with the machine’s time zone offset from UTC or with the name of the time zone." — https://www.elastic.co/docs/reference/beats/filebeat/add-locale
- **add_nomad_metadata** — "The `add_nomad_metadata` processor adds fields with relevant metadata for applications deployed in Nomad." — https://www.elastic.co/docs/reference/beats/filebeat/add-nomad-metadata
- **add_observer_metadata** — "The `add_observer_metadata` processor annotates each event with relevant metadata from the observer machine." — https://www.elastic.co/docs/reference/beats/filebeat/add-observer-metadata
- **add_process_metadata** — "The `add_process_metadata` processor enriches events with information from running processes, identified by their process ID (PID)." — https://www.elastic.co/docs/reference/beats/filebeat/add-process-metadata
- **add_tags** — "The `add_tags` processor adds tags to a list of tags." — https://www.elastic.co/docs/reference/beats/filebeat/add-tags
- **append** — "The `append` processor appends one or more values to an existing array if the target field already exists and it is an array." — https://www.elastic.co/docs/reference/beats/filebeat/append
- **community_id** — "The `community_id` processor computes a network flow hash according to the Community ID Flow Hash specification." — https://www.elastic.co/docs/reference/beats/filebeat/community-id
- **convert** — "The `convert` processor converts a field in the event to a different type, such as converting a string to an integer." — https://www.elastic.co/docs/reference/beats/filebeat/convert
- **copy_fields** — "The `copy_fields` processor takes the value of a field and copies it to a new field." — https://www.elastic.co/docs/reference/beats/filebeat/copy-fields
- **decode_base64_field** — "The `decode_base64_field` processor specifies a field to base64 decode." — https://www.elastic.co/docs/reference/beats/filebeat/decode-base64-field
- **decode_cef** — "The `decode_cef` processor decodes Common Event Format (CEF) messages." — https://www.elastic.co/docs/reference/beats/filebeat/processor-decode-cef
- **decode_csv_fields** — "The `decode_csv_fields` processor decodes fields containing records in comma-separated format (CSV)." — https://www.elastic.co/docs/reference/beats/filebeat/decode-csv-fields
- **decode_duration** — "The `decode_duration` processor decodes a Go-style duration string into a specific `format`." — https://www.elastic.co/docs/reference/beats/filebeat/decode-duration
- **decode_json_fields** — "The `decode_json_fields` processor decodes fields containing JSON strings and replaces the strings with valid JSON objects." — https://www.elastic.co/docs/reference/beats/filebeat/decode-json-fields
- **decode_xml** — "The `decode_xml` processor decodes XML data that is stored under the `field` key." — https://www.elastic.co/docs/reference/beats/filebeat/decode-xml
- **decode_xml_wineventlog** — "The `decode_xml_wineventlog` processor decodes Windows Event Log data in XML format that is stored under the `field` key." — https://www.elastic.co/docs/reference/beats/filebeat/decode-xml-wineventlog
- **decompress_gzip_field** — "The `decompress_gzip_field` processor specifies a field to gzip decompress." — https://www.elastic.co/docs/reference/beats/filebeat/decompress-gzip-field
- **detect_mime_type** — "The `detect_mime_type` processor attempts to detect a mime type for a field that contains a given stream of bytes." — https://www.elastic.co/docs/reference/beats/filebeat/detect-mime-type
- **dissect** — "The `dissect` processor tokenizes incoming strings using defined patterns." — https://www.elastic.co/docs/reference/beats/filebeat/dissect
- **dns** — "The `dns` processor performs DNS queries." — https://www.elastic.co/docs/reference/beats/filebeat/processor-dns
- **drop_event** — "The `drop_event` processor drops the entire event if the associated condition is fulfilled." — https://www.elastic.co/docs/reference/beats/filebeat/drop-event
- **drop_fields** — "The `drop_fields` processor specifies which fields to drop if a certain condition is fulfilled." — https://www.elastic.co/docs/reference/beats/filebeat/drop-fields
- **extract_array** — "The `extract_array` processor populates fields with values read from an array field." — https://www.elastic.co/docs/reference/beats/filebeat/extract-array
- **fingerprint** — "The `fingerprint` processor generates a fingerprint of an event based on a specified subset of its fields." — https://www.elastic.co/docs/reference/beats/filebeat/fingerprint
- **include_fields** — "The `include_fields` processor specifies which fields to export if a certain condition is fulfilled." — https://www.elastic.co/docs/reference/beats/filebeat/include-fields
- **move-fields** — "The `move_fields` processor moves event fields from one object into another." — https://www.elastic.co/docs/reference/beats/filebeat/move-fields
- **now** — "The `now` processor sets the current timestamp to the specified field of the event." — https://www.elastic.co/docs/reference/beats/filebeat/now
- **parse_aws_vpc_flow_log** — "The `parse_aws_vpc_flow_log` processor decodes AWS VPC Flow log messages." — https://www.elastic.co/docs/reference/beats/filebeat/processor-parse-aws-vpc-flow-log
- **rate_limit** — "The `rate_limit` processor limits the throughput of events based on the specified configuration." — https://www.elastic.co/docs/reference/beats/filebeat/rate-limit
- **registered_domain** — "The `registered_domain` processor reads a field containing a hostname and then writes the 'registered domain' contained in the hostname to the target field." — https://www.elastic.co/docs/reference/beats/filebeat/processor-registered-domain
- **rename** — "The `rename` processor specifies a list of fields to rename." — https://www.elastic.co/docs/reference/beats/filebeat/rename-fields
- **replace** — "The `replace` processor takes a list of fields to search for a matching value and replaces the matching value with a specified string." — https://www.elastic.co/docs/reference/beats/filebeat/replace-fields
- **script** — "The `script` processor executes Javascript code to process an event." — https://www.elastic.co/docs/reference/beats/filebeat/processor-script
- **syslog** — "The `syslog` processor parses RFC 3164 and/or RFC 5424 formatted syslog messages that are stored under the `field` key." — https://www.elastic.co/docs/reference/beats/filebeat/syslog
- **timestamp** — "The `timestamp` processor parses a timestamp from a field." — https://www.elastic.co/docs/reference/beats/filebeat/processor-timestamp
- **translate_ldap_attribute** — "The `translate_ldap_attribute` processor translates LDAP attributes into friendlier values." — https://www.elastic.co/docs/reference/beats/filebeat/processor-translate-guid
- **translate_sid** — "The `translate_sid` processor translates a Windows security identifier (SID) into an account name." — https://www.elastic.co/docs/reference/beats/filebeat/processor-translate-sid
- **truncate_fields** — "The `truncate_fields` processor truncates a field to a given size." — https://www.elastic.co/docs/reference/beats/filebeat/truncate-fields
- **urldecode** — "The `urldecode` processor specifies a list of fields to decode from URL encoded format." — https://www.elastic.co/docs/reference/beats/filebeat/urldecode

Count: 47 processor rows in the supported-processors list as fetched.

Notes on verbatim quotes:
- The `move-fields` row links to a page whose heading is "Move fields" and whose first sentence names the processor `move_fields`; the quote above follows that sentence.
- The `community_id` first sentence links onward to the Community ID Flow Hash specification; the quote above ends at the sentence period on the processor page.
- The `now` row in the index carries the annotation "Elastic Stack: Generally available since 9.1"; the quote above is from its processor page.

## Gaps

None. Every row on both index pages as fetched on 2026-12-08 was quoted above; no linked page failed to fetch.

