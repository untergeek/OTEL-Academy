---
measured_utc: 2026-12-08T20:23:47Z
host: hermes-researcher
---

# Logstash custom parse: official dissect and grok quotes

No made-up line is invented in this Finding. Below are only quotes that appear on the current official elastic.co pages fetched directly (no Firecrawl).

## Sources (direct elastic.co fetch, 2026-12-08)

- Dissect: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-dissect (HTML 200, .md sibling 200)
- Grok: https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-grok (HTML 200, .md sibling 200)
- Stdin input: https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-stdin (HTML 200, .md sibling 200)
- TCP input (checked for Q3): https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-tcp (HTML 200, .md sibling 200)

## Q1. Dissect filter page

Plugin version and date line, quoted from the page header:

- Plugin version: v1.3.0
- Released on: 2026-03-26

Mapping syntax. The `mapping` setting section states:

> A hash of dissections of `field => value`

The Sample configuration on the page shows a complete filter example that splits a string on a delimiter into named fields:

```
  filter {
    dissect {
      mapping => {
        "message" => "%{ts} %{+ts} %{+ts} %{src} %{} %{prog}[%{pid}]: %{msg}"
      }
    }
  }
```

The page's comma-delimiter dissection to create fields is:

```
%{name},%{addr1},%{addr2},%{addr3},%{city},%{zip}
```

What the page says happens when a key is missing. The Description section states, verbatim:

> All keys must be found and extracted for tokenization to be successful. If one or more keys cannot be found, an error occurs and the original event is not modified.

The `tag_on_failure` setting section adds:

> Append values to the `tags` field when dissection fails

with default value `["_dissectfailure"]`.

## Q2. Grok filter page

Plugin version and date line, quoted from the page header:

- Plugin version: v4.4.4
- Released on: 2026-02-11

Grok name-capture syntax. The Grok Basics section states:

> The syntax for a grok pattern is `%{SYNTAX:SEMANTIC}`

One complete filter example on the page that names captures, quoted verbatim:

```
    filter {
      grok {
        match => { "message" => "%{IP:client} %{WORD:method} %{URIPATHPARAM:request} %{NUMBER:bytes} %{NUMBER:duration}" }
      }
    }
```

The page then lists the resulting fields as: `client`, `method`, `request`, `bytes`, `duration`.

No pattern besides those shown on the page is written in this Finding.

## Q3. Minimum input example for reading a raw line

The dissect page's own examples contain no input block. Grep of the fetched dissect .md for `input {` returned zero hits.

The stdin input page is therefore quoted. Its Description states:

> Read events from standard input.
> By default, each event is assumed to be one line. If you want to join lines, you'll want to use the multiline codec.

The only `input {` example on the stdin page (in the `id` section) is:

```
input {
  stdin {
    id => "my_plugin_id"
  }
}
```

The stdin page states no example with fewer settings than this one; the minimum shown is the bare `stdin { }` block above. The `codec` setting default is quoted as ` "line" ` (the page's default-value line reads: Default value is `"line"`).

For comparison, the tcp input page's minimum shown `input {` example (log4j2 section) is:

```
input {
  tcp {
    port => 12345
    codec => json
  }
}
```

The dissect page does not include an input, so no second input was needed and none is double-quoted beyond this comparison line.

## Gaps

- No Logstash numeric version line appears on either plugin page; only Plugin version / Released on lines are stated, quoted above.
- No made-up line is proposed for the course; the course must supply its own line per the brief.
