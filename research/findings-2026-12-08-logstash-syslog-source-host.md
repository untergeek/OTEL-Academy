---
measured_utc: 2026-12-08T19:16:19Z
host: researcher
topic: logstash-syslog-source-host
doc_type: Finding
---

# Logstash syslog input (v3.7.1): source field set for TCP connections

## Answer

Yes, the syslog input sets a source field on every event it decodes from a TCP (and UDP) connection, but it sets the peer **IP address, not a resolved hostname**. There is no reverse DNS lookup on this path.

- ECS compatibility **off** (`disabled`): the field is `host`. `event.set(@host_key, ip)` sets top-level `host` to the peer IP string.
- ECS compatibility **on** (`v1`, and `v8` maps to `v1`): the field is `[host][ip]`. The IP goes under the ECS `host` object as `host.ip`.

That is separate from the hostname carried **inside** the syslog message body, which the grok pattern `SYSLOGBASE2` captures as `logsource` (disabled) / `[host][hostname]` (ECS v1) from logstash-patterns-core. In ECS mode the two coexist as one `host` object: `hostname` from the message, `ip` from the TCP peer. The plugin spec proves this: a peer `192.168.0.10` plus message hostname `precision` yields `event.get('host')` eql `{'hostname'=>'precision','ip'=>'192.168.0.10'}`.

With PROXY protocol v1 enabled, the IP is replaced by the PROXY header's client IP (`pp_info[2]`), still an IP, not a hostname.

## Corrections to premises in the brief

1. **It does not use the TCP input.** The syslog plugin implements its own `tcp_listener`/`tcp_receiver` with its own `TCPServer`. A repo-wide check at v3.7.1 finds no reference to `LogStash::Inputs::Tcp` or `logstash-input-tcp`. Consequences: the TCP input's `[@metadata][input][tcp][source][name]` / `[host]` metadata and its `dns_reverse_lookup_enabled` behaviour do **not** apply to syslog events. The TCP input resolves the source name via reverse DNS (default `true`); the syslog input sets `do_not_reverse_lookup = true` on both its TCP and UDP sockets, so its field is always the literal peer IP.
2. **The value is not a remote hostname.** `tcp_receiver` reads `socket.peeraddr`, taking `peer_addr[3]` as `ip`. No hostname resolution happens anywhere on the path. Any "hostname" on the event comes only from the syslog message's own hostname field via grok, not from the connection.

## Documentation check

- **Syslog input page** (https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-syslog, plugin v3.7.1): does **not** document this field. Its `ecs_compatibility` section gives only the example `[log][syslog][priority]`, and its `host` setting means "The address to listen on." (default `0.0.0.0`). Neither `host` as an event field nor `[host][ip]` is named as a field set from the connection.
- **TCP input page** (https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-tcp, plugin v7.0.15): documents connection metadata in its "Event Metadata and the Elastic Common Schema (ECS)" table — source name as `[@metadata][input][tcp][source][name]` (ECS) or `[host]` (disabled), source ip as `[@metadata][input][tcp][source][ip]` or `[@metadata][ip_address]`, source port likewise, plus proxy and SSL rows. However, the syslog input sets **none** of those fields: no `@metadata`, no port, and `[host]` on syslog events holds an IP, whereas on TCP events `[host]` (disabled) holds the sender's name. So the literal name `host` appears on the TCP page for a different field/value, and `[host][ip]` appears on **neither** page; the syslog field names are documented only in code.

## Source quotes

Repo `logstash-plugins/logstash-input-syslog`, tag `v3.7.1`, peeled commit `cc3880a3f2d4bf436a6ffaa6fc777842e7589a93` (lightweight tag; local `HEAD` == `v3.7.1^{commit}`). File: https://github.com/logstash-plugins/logstash-input-syslog/blob/v3.7.1/lib/logstash/inputs/syslog.rb

Field selection (line 98):

```text
    @host_key = ecs_select[disabled:'host', v1:'[host][ip]']
```

ECS mixin (line 29): `include LogStash::PluginMixins::ECSCompatibilitySupport(:disabled, :v1, :v8 => :v1)`

The set, in `decode` (lines 285-292):

```text
  def decode(ip, output_queue, data)
    @codec.decode(data) do |event|
      decorate(event)
      event.set(@host_key, ip)
      syslog_relay(event)
      output_queue << event
      metric.increment(:events)
    end
```

Peer IP extraction, `tcp_receiver` (lines 243-245):

```text
  def tcp_receiver(output_queue, socket)
    peer_addr = socket.peeraddr
    ip, port = peer_addr[3], peer_addr[1]
```

No reverse lookup, `tcp_listener` (line 211): `@tcp.do_not_reverse_lookup = true` (UDP same at line 192).

PROXY override, lines 262-265:

```text
          ip = pp_info[2]
          port = pp_info[3]
```

Spec corroboration, `spec/inputs/syslog_spec.rb` lines 374-381 (same tag; file URL https://github.com/logstash-plugins/logstash-input-syslog/blob/v3.7.1/spec/inputs/syslog_spec.rb):

```text
      it "sets host IP" do
        expect( socket ).to receive(:peeraddr).and_return(["AF_INET", 514, "192.168.0.10", "192.168.0.10"])
        subject.send :tcp_receiver, queue, socket

        expect( queue.size ).to eql 1
        event = queue.pop
        expect( event.get('host') ).to eql 'hostname' => 'precision', 'ip' => '192.168.0.10'
      end
```

Message-body hostname (distinct field), from `logstash-plugins/logstash-patterns-core` `main` @ `74a4098582d3331a2b9b18c04d2446f2c0efb648` (measured 2026-12-08; supporting only, not the v3.7.1 pin): legacy `SYSLOGBASE2` captures `%{SYSLOGHOST:logsource}`, ecs-v1 captures `%{SYSLOGHOST:[host][hostname]}`.

## Gaps

- Exact `Event#set` semantics for the bare `'host'` key versus `'[host][ip]'` live in Logstash core, not this plugin repo; the plugin spec's `event.get('host')` hash assertion is the measured corroboration used here.
- logstash-patterns-core was measured at current `main`, not at a version pinned to syslog v3.7.1's March 2025 release; the `SYSLOGBASE2` mapping is quoted as supporting evidence for the message-hostname distinction only, and the TCP-source-IP answer does not depend on it.
