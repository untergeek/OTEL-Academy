---
measured_utc: 2026-12-08T19:22:40Z
host: researcher
topic: logstash-syslog-program
doc_type: Finding
---

# Logstash syslog input v3.7.1: does the default grok extract an application/program name?

## Answer

Yes. The default grok pattern is `<%{POSINT:priority}>%{SYSLOGLINE}` (ECS off) or `<%{POSINT:[log][syslog][priority]:int}>%{SYSLOGLINE}` (ECS v1/v8), and SYSLOGLINE expands through SYSLOGBASE2 to SYSLOGPROG, which captures the program/application (TAG) token:

- **ECS compatibility off (disabled): `program`** (plus optional `pid` from `[pid]`).
- **ECS compatibility on (v1, and v8 maps to v1): `[process][name]`** (plus `[process][pid]`).

There is no field literally named `application`, `app`, or `tag` in this BSD-style (RFC 3164) path. The same program token is captured only under those two names. Separately, the pattern also captures the message hostname as `logsource` (disabled) / `[host][hostname]` (v1) and the body as `message`.

## The default pattern (plugin source)

Repo `logstash-plugins/logstash-input-syslog`, tag `v3.7.1`, peeled commit `cc3880a3f2d4bf436a6ffaa6fc777842e7589a93` (lightweight tag; local HEAD == `v3.7.1^{commit}`; release commit dated 2025-03-04). File: https://github.com/logstash-plugins/logstash-input-syslog/blob/v3.7.1/lib/logstash/inputs/syslog.rb

Lines 100-103:

    @grok_pattern ||= ecs_select[
        disabled:"<%{POSINT:#{@priority_key}}>%{SYSLOGLINE}",
        v1:"<%{POSINT:#{@priority_key}:int}>%{SYSLOGLINE}"
    ]

with `@priority_key` = `priority` (disabled) / `[log][syslog][priority]` (v1) at lines 91-93, ECS mixin `include LogStash::PluginMixins::ECSCompatibilitySupport(:disabled, :v1, :v8 => :v1)` at line 29, and the Grok filter constructed with `"ecs_compatibility" => ecs_compatibility` ("use ecs-compliant patterns", line 109) so a bare `%{SYSLOGLINE}` resolves to the legacy or ecs-v1 pattern file respectively.

## Expansion at the pinned patterns

The plugin's gemspec and CHANGELOG name **no** `logstash-patterns-core` version: the gemspec's runtime dependencies are `logstash-core-plugin-api`, `logstash-mixin-ecs_compatibility_support ~> 1.2`, `concurrent-ruby`, `stud`, `logstash-codec-plain`, `logstash-filter-grok >= 4.4.1`, `logstash-filter-date` (zero hits for `patterns-core` in gemspec and CHANGELOG at v3.7.1). The patterns come from `logstash-plugins/logstash-patterns-core`. Per the brief's fallback rule this Finding quotes them at the last commit dated at or before the plugin release 2025-03-04: `f01f3f34cfab13a28b0822bdba33db41823cb1d8` (2022-06-17), which is exactly tag `v4.3.4` (`v4.3.4^{commit}` == that SHA). No later commit touches the four syslog pattern files (`git log f01f3f3..HEAD -- <those files>` is empty; `git diff f01f3f3 HEAD` on them is empty), so the quoted text is byte-identical at current main `74a4098...` as well; only the pre-2025-03-04 pin is cited as the answer.

### SYSLOGLINE -> SYSLOGBASE2

`patterns/legacy/linux-syslog` line 9 and `patterns/ecs-v1/linux-syslog` line 9 are identical:

    SYSLOGLINE %{SYSLOGBASE2} %{GREEDYDATA:message}

`SYSLOGBASE2`, legacy line 3 (`patterns/legacy/linux-syslog:3`):

    SYSLOGBASE2 (?:%{SYSLOGTIMESTAMP:timestamp}|%{TIMESTAMP_ISO8601:timestamp8601}) (?:%{SYSLOGFACILITY} )?%{SYSLOGHOST:logsource}+(?: %{SYSLOGPROG}:|)

`SYSLOGBASE2`, ecs-v1 line 3 (`patterns/ecs-v1/linux-syslog:3`):

    SYSLOGBASE2 (?:%{SYSLOGTIMESTAMP:timestamp}|%{TIMESTAMP_ISO8601:timestamp})(?: %{SYSLOGFACILITY})?(?: %{SYSLOGHOST:[host][hostname]})?(?: %{SYSLOGPROG}:)?

Both call `%{SYSLOGPROG}` (optionally followed by `:`). Note the optional-colon asymmetry: legacy requires the colon to take the program at all (`(?: %{SYSLOGPROG}:|)` — either ` program:` or nothing), while ecs-v1 makes the whole ` %{SYSLOGPROG}:` group optional but still requires the colon when present.

### SYSLOGPROG -> PROG (the capture)

`patterns/legacy/grok-patterns:83` (line 82 defines `PROG [\x21-\x5a\x5c\x5e-\x7e]+`):

    SYSLOGPROG %{PROG:program}(?:\[%{POSINT:pid}\])?

`patterns/ecs-v1/grok-patterns:83` (PROG identical at line 82):

    SYSLOGPROG %{PROG:[process][name]}(?:\[%{POSINT:[process][pid]:int}\])?

So the TAG/program token is captured as **`program`** with ECS off and **`[process][name]`** with ECS on, and an optional bracketed pid as `pid` / `[process][pid]`. No capture named `application`, `app`, or `tag` appears on this path.

## Downstream of the grok (plugin code, same tag)

After grok, the v1 branch sets `[event][original]` and calls `set_service_fields(event)` (lines 112-119, 390-395), which sets `[service][type]` from the `service_type` config — a static plugin setting, NOT the program token captured above. The date filter then consumes `timestamp` (lines 121-135). Nothing in the plugin renames `program` / `[process][name]`.

## Spec example at tag v3.7.1

`spec/inputs/syslog_spec.rb` (https://github.com/logstash-plugins/logstash-input-syslog/blob/v3.7.1/spec/inputs/syslog_spec.rb) contains **no example asserting `program`, `[process][name]`, `pid`, or `[process][pid]` on a parsed event** (zero hits for `program`/`process`/`pid` in the 437-line file). Its only syslog input line is line 34:

    SYSLOG_LINE = "<164>Oct 26 15:19:25 1.2.3.4 %ASA-4-106023: Deny udp src DRAC:10.1.2.3/43434 dst outside:192.168.0.1/53 by access-group \"acl_drac\" [0x0, 0x0]"

i.e. `<PRI>TIMESTAMP HOST TAG: message` where the TAG is `%ASA-4-106023`. The spec asserts only `priority`/`facility`/`severity` (lines 72-74), `host`/`[host][ip]` (line 109, 380), `message`, `tags`, and `[event][original]` (line 349) — never the program field. So the requested "one syslog_spec.rb example showing the program field on a parsed event" **does not exist at v3.7.1**; the field names above rest on the pattern files, and the spec's SYSLOG_LINE shows the TAG position in the message this pattern captures.

## Gaps

- Exact patterns-core version shipped with Logstash core 8.x is not stated in the syslog plugin's gemspec/CHANGELOG; the `v4.3.4 @ f01f3f3 (2022-06-17)` pin is the brief's fallback: last commit dated at or before plugin release 2025-03-04. The four syslog pattern files are unchanged between that commit and current main `74a4098582d3331a2b9b18c04d2446f2c0efb648`, so this pin carries no freshness risk for these patterns.
- Whether `program` / `[process][name]` survive later pipeline stages is out of scope and unmeasured.
- No `logsource` / `[host][hostname]` hostname analysis beyond naming (measured in findings-2026-12-08-logstash-syslog-source-host).
