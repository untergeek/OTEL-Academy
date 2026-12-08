---
measured_utc: 2026-12-08T16:57:42Z
host: hermes-researcher
topic: logstash-persistent-queues-conditionals
doc_type: Finding
---

# Logstash persistent queues and conditional if/else — official elastic.co docs

Scope: elastic.co Logstash docs only; fetched directly (no Firecrawl). Measured 2026-12-08. No comparison to Beats, Agent, or the Collector.

## Q1 — Persistent queues: on disk, default, limit / data-loss caveat

Primary page:
- Heading: `Persistent queues (PQ)`
- URL: https://www.elastic.co/docs/reference/logstash/persistent-queues
- Version/date the page states: frontmatter `applies_to:` lists `Elastic Cloud Serverless: Generally available` and `Elastic Stack: Generally available`. No numeric Logstash version or Last-modified date appears in the fetched page. Recorded as unpinned beyond that applies-to line.

Whether on disk — quoted:
> "A Logstash persistent queue helps protect against data loss during abnormal termination by storing the in-flight message queue to disk."

Corroborating line on the same page, under `Queues and data resiliency` (https://www.elastic.co/docs/reference/logstash/queues-data-resiliency, same applies-to): "Persistent queues (PQ) protect against data loss by storing events in an internal queue on disk."

Default — quoted, not invented:
> "Persistent queues are disabled by default. To enable them, check out Configuring persistent queues."

Under `Configuring persistent queues`, definition for `queue.type`:
> "Specify `persisted` to enable persistent queues. By default, persistent queues are disabled (default: `queue.type: memory`)."

The default queue is therefore memory, per that definition. The Memory queue page (https://www.elastic.co/docs/reference/logstash/memory-queue, same applies-to) states:
> "By default, Logstash uses in-memory bounded queues between pipeline stages (inputs → pipeline workers) to buffer events. If Logstash experiences a temporary machine failure, the contents of the memory queue will be lost."

Stated limit / data-loss caveats — quoted from `Limitations of persistent queues` on the Persistent queues page:
- "Input plugins that do not use a request-response protocol cannot be protected from data loss. Tcp, udp, zeromq push+pull, and many other inputs do not have a mechanism to acknowledge receipt to the sender. (Plugins such as beats and http, which **do** have an acknowledgement capability, are well protected by this queue.)"
- "Data may be lost if an abnormal shutdown occurs before the checkpoint file has been committed."
- "A persistent queue does not handle permanent machine failures such as disk corruption, disk failure, and machine loss. The data persisted to disk is not replicated."

Size defaults stated on the same page:
- `queue.max_bytes`: "The total capacity of *each queue* in number of bytes." / "The default is 1024mb (1gb)."
- `queue.page_capacity`: "The default size of 64mb is a good value for most users"
- `queue.max_events`: "The maximum number of events not yet read by the pipeline worker. The default is 0 (unlimited)."

No numeric Logstash version is stated on the page; do not read a version into this finding.

## Q2 — Conditional if / else if / else, and catching a filter failure

Primary page:
- Heading: `Accessing event data and fields`, section `Conditionals`
- URL: https://www.elastic.co/docs/reference/logstash/event-dependent-configuration
- Version/date the page states: frontmatter `applies_to:` lists `Elastic Cloud Serverless: Generally available` and `Elastic Stack: Generally available`. No numeric Logstash version or Last-modified date appears in the fetched page.

What the page says — quoted:
> "Conditionals in Logstash look and act the same way they do in programming languages. Conditionals support `if`, `else if` and `else` statements and can be nested."

Syntax the page shows — quoted verbatim:
```js
if EXPRESSION {
  ...
} else if EXPRESSION {
  ...
} else {
  ...
}
```

Operators the page lists:
- "equality: `==`,  `!=`,  `<`,  `>`,  `<=`, `>=`"
- "regexp: `=~`, `!~` (checks a pattern on the right against a string value on the left)"
- "inclusion: `in`, `not in`"
- "Supported boolean operators are: `and`, `or`, `nand`, `xor`"
- "Supported unary operators are: `!`"

Stated limit on conditionals — quoted from a note on the same page:
> "Sprintf date/time format in conditionals is not currently supported."

Whether a conditional can catch a filter failure and take another path:
- The page does not state that a conditional catches a filter failure and takes another path. It states the opposite for an evaluation error:
> "If an expression generates an error when it is evaluated, event processing stops and a warning message is written to the log. For example, comparing integer value `100` with string value `\"100\"` cannot be evaluated with certainty, and so processing stops and the error is logged."

## Gaps

- Whether a conditional can catch a filter failure and take another path: not stated on the fetched Conditionals page. Gapped per brief; no such claim is made in this Finding. The Dead letter queues page (https://www.elastic.co/docs/reference/logstash/dead-letter-queues) notes the dead letter queue "is used for documents with response codes of 400 or 404" and "when a conditional evaluation encounter an error" — that is dead-letter routing, not an `else` branch catching a filter failure, and was not promoted into an `else`-catch claim.
- Numeric Logstash version / Last-modified date: not stated on either fetched page beyond `applies_to: Generally available`. Gapped; not borrowed from a sibling page.
- No other Logstash docs were used. No Beats, Agent, or Collector comparison was made.

## Evidence

- https://www.elastic.co/docs/reference/logstash/persistent-queues (.md sibling, fetched directly)
- https://www.elastic.co/docs/reference/logstash/memory-queue (.md sibling, fetched directly)
- https://www.elastic.co/docs/reference/logstash/queues-data-resiliency (.md sibling, fetched directly)
- https://www.elastic.co/docs/reference/logstash/event-dependent-configuration (.md sibling, fetched directly)

Prior Atlas recall searched for `Logstash persistent queue conditional if else filter failure`; no fresh matching Finding was reused.
