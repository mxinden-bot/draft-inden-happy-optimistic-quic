---
title: "Optimistic QUIC: Attempting HTTP/3 Without a Signal"
abbrev: "Optimistic QUIC"
category: std

docname: draft-inden-happy-optimistic-quic-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "HAPPY Working Group"
keyword:
 - quic
 - http/3
 - happy eyeballs
 - alt-svc
 - svcb
venue:
  group: "HAPPY"
  type: "Working Group"
  mail: "happy@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/happy/"
  github: "mxinden-bot/draft-inden-happy-optimistic-quic"
  latest: "https://mxinden-bot.github.io/draft-inden-happy-optimistic-quic/draft-inden-happy-optimistic-quic.html"

author:
 -
    fullname: Max Inden
    organization: Mozilla
    email: minden@mozilla.com

normative:
  QUIC: RFC9000
  QUIC-TLS: RFC9001
  QUIC-RECOVERY: RFC9002
  HTTP3: RFC9114
  ALTSVC: RFC7838
  SVCB: RFC9460
  HEV3: I-D.ietf-happy-happyeyeballs-v3

informative:
  HTTP: RFC9110
  TLS: RFC8446
  HSTS: RFC6797
  HEV2: RFC8305
  QUIC-VN: RFC9368
  ECH: RFC9849
  ADOPTION: RFC8170
  IMPL-STATUS: RFC7942
  OPTIMISTIC-DNS: I-D.gakiwate-dnsop-optimistic-dns
  ECDHE-MLKEM: I-D.ietf-tls-ecdhe-mlkem
  CONNECT-UDP: RFC9298

  FF-WIN10-HTTPS:
    title: "Add pref for resolving HTTPS records using native resolver on win 10"
    target: https://bugzilla.mozilla.org/show_bug.cgi?id=1873461
    author:
      - org: Mozilla
    date: 2024-01-08
  FF-WIN10-STUB:
    title: "best-effort HTTPS RR stub resolver on <= Windows 10 (work around broken DnsQuery_A)"
    target: https://bugzilla.mozilla.org/show_bug.cgi?id=2055908
    author:
      - org: Mozilla
    date: 2026-07-17
  FF-SETUP:
    title: "Save a round trip: With HTTP/3 and Happy Eyeballs v3"
    target: https://mxinden-bot.github.io/slides/15-perfnow/
    author:
      - fullname: Max Inden
    date: 2026-11-20
    seriesinfo:
      "performance.now()": "2026, Amsterdam"
  FF-IETF126:
    title: "A Browser's Perspective: Firefox Networking Telemetry"
    target: https://datatracker.ietf.org/meeting/126/materials/slides-126-maprg-updated-a-browsers-perspective-surprises-and-insights-from-firefox-networking-telemetry
    author:
      - fullname: Max Inden
    date: 2026-07
    seriesinfo:
      "IETF 126": MAPRG
  FF-IETF127:
    title: "Happy Eyeballs v3 in Firefox: update since IETF 126"
    target: https://datatracker.ietf.org/meeting/127/materials/slides-127-happy-firefox-partial-rollout-report-01
    author:
      - fullname: Max Inden
    date: 2026-11-16
    seriesinfo:
      "IETF 127": HAPPY
  HAPPY-IETF127-MINUTES:
    title: "HAPPY Working Group, IETF 127, Minutes"
    target: https://github.com/ietf-wg-happy/wg-materials/blob/main/ietf127/minutes.md
    author:
      - org: IETF HAPPY Working Group
    date: 2026-11-16
  FF-H3-SHARE:
    title: "GLAM: networking.http_response_version"
    target: https://glam.telemetry.mozilla.org/fog/probe/networking_http_response_version/explore
    author:
      - org: Mozilla
    date: false
  LE-2016:
    title: "Progress Towards 100% HTTPS, June 2016"
    target: https://letsencrypt.org/2016/06/22/https-progress-june-2016
    author:
      - fullname: Josh Aas
        org: Internet Security Research Group
    date: 2016-06-22
  CHROME-68:
    title: "A secure web is here to stay"
    target: https://security.googleblog.com/2018/02/a-secure-web-is-here-to-stay.html
    author:
      - org: Google
    date: 2018-02-08
  CHROME-90:
    title: "A safer default for navigation: HTTPS"
    target: https://blog.chromium.org/2021/03/a-safer-default-for-navigation-https.html
    author:
      - org: Google
    date: 2021-03-23
  CHROME-115:
    title: "Intent to Ship: HTTPS Upgrades"
    target: https://groups.google.com/a/chromium.org/g/blink-dev/c/cAS525en8XE
    author:
      - fullname: Chris Thompson
    date: 2023-05-24
  FIREFOX-136:
    title: "Firefox 136.0 Release Notes"
    target: https://www.mozilla.org/en-US/firefox/136.0/releasenotes/
    author:
      - org: Mozilla
    date: 2025-03-04
  CHROME-154:
    title: "HTTPS by default"
    target: https://blog.google/security/https-by-defau/
    author:
      - fullname: Chris Thompson
      - fullname: Mustafa Emre Acer
      - fullname: Serena Chen
      - fullname: Joe DeBlasio
      - fullname: Emily Stark
      - fullname: David Adrian
    date: 2025-10-28
  NEQO-4401:
    title: "feat(transport): add single handshake flight option"
    target: https://github.com/mozilla/neqo/pull/4401
    author:
      - org: Mozilla
    date: false
  HE-167:
    title: "Optimistic QUIC"
    target: https://github.com/mozilla/happy-eyeballs/pull/167
    author:
      - org: Mozilla
    date: false
  FF-1914201:
    title: "Optimistic HTTP/3"
    target: https://bugzilla.mozilla.org/show_bug.cgi?id=1914201
    author:
      - org: Mozilla
    date: false

--- abstract

An HTTP client that knows nothing about the protocols an origin supports
uses TCP for its first connection to that origin. HTTP/3 is used only
once the origin advertises it, with an Alt-Svc header field on an
earlier response or with an HTTPS DNS record.

This document specifies Optimistic QUIC. When a client has no signal
about HTTP/3 support for an "https" origin, it makes one HTTP/3
connection attempt in parallel with its usual TCP attempts. The attempt
sends a single handshake flight and is never retransmitted. A client
that gets no answer before its first probe timeout abandons the attempt
without sending anything further. This bounds the cost of the attempt
against servers that do not support QUIC. An origin opts out by
advertising its protocols without HTTP/3, or by not answering QUIC on
its port.


--- middle

# Introduction

HTTP/3 {{HTTP3}} runs over QUIC {{QUIC}}. Because QUIC runs over UDP and
earlier versions of HTTP run over TCP, a client has to decide which
transport to use before it sends its first packet. Today, a client
learns that an origin supports HTTP/3 in one of two ways:

* An Alt-Svc header field {{ALTSVC}} on an earlier HTTP response. This
  only helps connections that follow a connection over TCP.

* An HTTPS DNS record {{SVCB}} that lists "h3" in its "alpn" parameter.
  This helps from the first connection, but only for origins that
  publish such a record, and only for clients that can resolve it.

Without either signal, the client uses TCP. This document calls the
absence of both "no signal".

No signal is the common case. In Firefox 160 Release, 56% of
connections had no HTTP/3 signal at all, and only 10% learned about
HTTP/3 from an HTTPS record before connecting {{FF-IETF127}}. Some
clients cannot resolve HTTPS records at all. On Windows 10, the system
DNS API does not return HTTPS records to applications
{{FF-WIN10-HTTPS}}. Windows 10 accounts for roughly 30% of Firefox
desktop clients {{FF-WIN10-STUB}}. Unless these clients use DNS over
HTTPS, they only use HTTP/3 after a first connection over TCP has
delivered an Alt-Svc header field. On Firefox Nightly, about 13% of
navigations used HTTP/3 on Windows 10, compared to about 23% on
Windows 11 {{FF-WIN10-STUB}}.

The first connection matters for latency. QUIC combines the transport
and cryptographic handshakes, so it needs one round trip before the
client can send a request, while TCP with TLS 1.3 {{TLS}} needs two. In
Firefox 159 Release, the median connection setup time to servers that
support HTTP/3 was 67 milliseconds over TCP and TLS, and 28 milliseconds
over QUIC {{FF-SETUP}}. (The TCP side of this comparison is mostly first
visits, before Alt-Svc is known, and fallbacks from HTTP/3.)

{{Section 3.1 of HTTP3}} already allows a client to attempt HTTP/3
directly, by establishing a QUIC connection to the address and port of
an "https" URI, and it says that a client SHOULD fall back to TCP when
this fails. It does not say when such an attempt is worth making, how
long the client waits for an answer, or how an operator can avoid the
attempts. A client that simply treats every origin as an HTTP/3 origin
retransmits its Initial packets to servers that will never answer them.

This document specifies a bounded way to make such an attempt, called
Optimistic QUIC. When there is no signal, the client makes one extra
HTTP/3 connection attempt in parallel with its usual TCP attempts. The
client sends its first handshake flight once and never retransmits it.
If the server sends nothing back before the first probe timeout, the
client abandons the attempt. The TCP attempts run exactly as they would
without the optimistic attempt, so a failed optimistic attempt does not
delay the connection.

This only requires a change to clients. {{ADOPTION}} observes that a
transition is easiest when a change made by one party benefits that
party. A server operator that has already deployed HTTP/3 benefits from
Optimistic QUIC without publishing anything. The web made a similar
change when browsers started to try HTTPS before HTTP, which
{{https-precedent}} describes.

## Relationship to Happy Eyeballs

Happy Eyeballs Version 3 {{HEV3}} defines how a client races connection
attempts across address families, transport protocols and the
endpoints described by SVCB and HTTPS records. When there is no signal,
all endpoints a client resolves for an "https" origin support only
TCP-based versions of HTTP, as far as the client knows. This document
adds one connection attempt to that race. It does not change the order
or timing of any other attempt.

## Scope

This document applies to HTTP clients that support HTTP/3 and connect
directly to the server of an "https" origin. Connections through an
HTTP proxy, including proxies that support UDP proxying
{{CONNECT-UDP}}, are out of scope. HTTP/3 cannot serve "http" URIs
directly ({{Section 3.1.2 of HTTP3}}), so they are out of scope too.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms "endpoint", "Connection Attempt Delay" and
"Resolution Delay" as defined in {{HEV3}}, and the terms "ServiceMode"
and "SVCB ALPN set" as defined in {{SVCB}}.

Signal:
: Information that tells the client which application protocols an
  origin supports. In this document, a signal is either a valid Alt-Svc
  entry for the origin ({{Section 2.2 of ALTSVC}}), or a ServiceMode
  HTTPS record for the origin ({{SVCB}}). A signal can list HTTP/3, or
  it can list only other protocols.

Optimistic attempt:
: An HTTP/3 connection attempt that a client makes without a signal, as
  specified in this document.

Single-flight mode:
: The state of an optimistic attempt from the time it sends its first
  packet until it receives a response from the server.


# Starting an Optimistic Attempt {#when}

A client MAY make an optimistic attempt for a connection to an origin
when all of the following are true:

1. The origin's scheme is "https".

2. The client supports HTTP/3, and HTTP/3 is not disabled for the
   connection.

3. The client connects directly to the origin's server, not through a
   proxy.

4. The client has no signal for the origin. In particular:

   * The client has no valid Alt-Svc entry for the origin, whether or
     not that entry lists HTTP/3.

   * The client has not received a ServiceMode HTTPS record for the
     origin. A pending HTTPS query, a negative answer, a failed query
     or a query that the client cannot make is not a signal. A stale
     HTTPS record that the client uses while it waits for a fresh one,
     as described in {{OPTIMISTIC-DNS}}, is a signal.

A client MUST NOT make an optimistic attempt when it has a signal for
the origin. When the signal lists HTTP/3, the client attempts HTTP/3 as
the signal describes, following {{HEV3}}. When the signal does not list
HTTP/3, the origin has opted out, and the client uses only the
protocols that the signal lists.

A client MUST NOT make more than one optimistic attempt per connection
establishment, that is, per run of the Happy Eyeballs algorithm
{{HEV3}}.

The requirements of {{Section 6.3 of HEV3}} that make a client pend the TLS handshake
until SVCB responses arrive, for example to use Encrypted Client Hello
{{ECH}}, apply to the optimistic attempt as to any other QUIC
connection attempt. A client that has to pend the handshake starts the
optimistic attempt only once it knows that there is no ServiceMode
HTTPS record for the origin, or once it has given up waiting for one.


# Making an Optimistic Attempt {#attempt}

## Endpoint

The client makes the optimistic attempt to the first IP address of the
preferred address family in the list that {{Section 5 of HEV3}}
produces. If there is no address of the preferred address family, the
client uses the first address of the other family. The UDP port is the
port of the origin, explicit or the default port for "https"
({{Section 3.1 of HTTP3}}). The client uses the "h3" ALPN token in the
TLS handshake.

The client makes only one optimistic attempt, to one address. If the
attempt fails because of a broken address family, the TCP attempts
still cover the other addresses.

## Timing

The client starts the optimistic attempt when it starts the first
connection attempt of {{Section 6 of HEV3}}. It MAY send the first
packet of the optimistic attempt shortly before or after the first
packet of that attempt, for example to avoid sending both in a burst,
as {{Section 6 of HEV3}} suggests.

The optimistic attempt does not take part in the timing of other
attempts:

* The client does not count the optimistic attempt as an attempt in
  progress when it computes the Connection Attempt Delay, or when it
  applies the lower bounds on that delay. Every other attempt starts at
  the time it would start without the optimistic attempt.

* The optimistic attempt does not wait for any other attempt.

The lower bound on the Connection Attempt Delay exists to avoid
congestion collapse under high packet loss ({{Section 6 of HEV3}}). The
optimistic attempt does not add to that risk, because it sends only one
flight, which it never retransmits.

## Single Handshake Flight

The optimistic attempt starts in single-flight mode. It sends the
client's first handshake flight as it would for any new QUIC connection:
Initial packets that carry the TLS ClientHello, in UDP datagrams that
are padded to at least 1200 bytes ({{Section 14.1 of QUIC}}).

While in single-flight mode, the client:

* MUST NOT retransmit any packet of its first flight;

* MUST NOT send probe packets when the probe timeout (PTO)
  ({{Section 6.2 of QUIC-RECOVERY}}) expires.

The client computes the PTO as it would for any new QUIC connection.
Without an earlier RTT sample, the first PTO expires after about one
second ({{Section 6.2.2 of QUIC-RECOVERY}}).

When the first PTO expires while the attempt is still in single-flight
mode, the client abandons the attempt. It discards the connection state
without sending a CONNECTION_CLOSE frame or any other packet. The
server has not answered, so there is likely nobody to inform.

The client MAY abandon the attempt earlier when it receives an
indication that no server is listening, such as an ICMP Port
Unreachable message. Such an indication is treated as an explicit error
in the sense of {{Section 6 of HEV3}}, but it does not affect the timing
of other attempts.

## Leaving Single-Flight Mode

When the client receives a datagram from the server's address and port
that contains a QUIC packet for the connection, the attempt leaves
single-flight mode. This includes a Version Negotiation packet
({{Section 6 of QUIC}}), a Retry packet ({{Section 17.2.5 of QUIC}}) and
packets that the client cannot decrypt yet. Any such packet shows that
something on the server's address and port answers QUIC.

Once the attempt has left single-flight mode, it continues as an
ordinary QUIC connection attempt. Loss detection and recovery follow
{{QUIC-RECOVERY}}, including probes on PTO expiry.

When a Version Negotiation packet makes the client start a new
connection with another QUIC version ({{Section 6.2 of QUIC}}), or when
the client uses compatible version negotiation {{QUIC-VN}}, the new
connection is an ordinary QUIC connection attempt and does not start in
single-flight mode.

## Outcome {#outcome}

The client determines whether the optimistic attempt succeeded as for
any QUIC connection attempt ({{Section 6.1 of HEV3}}).

When the optimistic attempt succeeds first, the client uses it and
cancels the other attempts as described in {{Section 6 of HEV3}}.

When another attempt succeeds first, the client cancels the optimistic
attempt, or lets it continue in the background, as {{Section 6 of
HEV3}} describes for preferred attempts that are still in progress.

When the optimistic attempt fails, the client only learns that the
server did not answer QUIC at that address and port at that time. A
failed optimistic attempt MUST NOT prevent HTTP/3 attempts that a signal
received later calls for, such as an Alt-Svc header field on the
response that the TCP connection delivers.

A client MAY remember that an optimistic attempt to an origin failed,
and skip optimistic attempts to that origin for a while. This lowers the
cost for origins without HTTP/3, but delays the discovery of HTTP/3 once
the origin deploys it. Such state is subject to the same rules as other
historical data in {{Section 5.3 of HEV3}}: it is partitioned like
other privacy-sensitive state, scoped to the network, and eventually
ignored, so that clients converge to the same behavior.

Once an optimistic attempt succeeds, the client handles any Alt-Svc
header field or HTTPS record it receives as usual.


# Interaction with Happy Eyeballs {#hev3}

## New DNS Answers

An HTTPS record can arrive after the client has started an optimistic
attempt. The record is a signal, and the client handles it as
{{Section 7 of HEV3}} describes for any new answer.

If the record lists HTTP/3, the client attempts HTTP/3 to the endpoints
the record describes. The optimistic attempt does not count as an
attempt to any of these endpoints, because the record can name another
target, another port or an ECH configuration. Both attempts can run in
parallel.

If the record does not list HTTP/3, the client MAY abandon the
optimistic attempt. If the attempt goes on and succeeds, the client has
reached a server that is authoritative for the origin
({{Section 3.1 of HTTP3}}), and can use it.

## Encrypted Client Hello

Without an HTTPS record, the client has no ECH configuration for the
origin, so the optimistic attempt does not use ECH. The TCP attempts
are in the same position.


# Operational Considerations {#operations}

## Opting Out {#opt-out}

An operator that does not want clients to attempt HTTP/3 to an origin
has three options:

* Publish a ServiceMode HTTPS record for the origin whose SVCB ALPN set
  does not include "h3", for example:

  ~~~ dns
  example.com. 3600 IN HTTPS 1 . alpn=h2
  ~~~

* Send an Alt-Svc header field whose alternatives do not include "h3".
  Note that "Alt-Svc: clear" removes the client's Alt-Svc entries
  ({{Section 3 of ALTSVC}}) and so leaves the client without a signal.

* Not answer QUIC on the origin's UDP port. A server that does not
  listen on that port costs the client one unanswered flight per
  connection establishment, or less if the server's host sends an ICMP
  Port Unreachable message.

A QUIC server that listens on the port, but does not want to serve an
origin over HTTP/3, for example because it serves HTTP/3 for other
origins on a shared address, can close the connection during the
handshake. The client then falls back to TCP right away, instead of
after a PTO.

## Gradual Deployment of HTTP/3

Operators often roll out HTTP/3 gradually, by advertising it to a part
of their clients first. Optimistic QUIC removes part of this control: a
client can reach HTTP/3 on any server that answers QUIC on the origin's
port, whether or not the operator advertised it. This concern was raised
at the HAPPY working group meeting at IETF 127
{{HAPPY-IETF127-MINUTES}}.

An operator can keep control by advertising its protocols without
HTTP/3 to the clients it does not want on HTTP/3, as {{opt-out}}
describes, and with HTTP/3 to the others. This does not reach clients
that cannot resolve HTTPS records and have not yet received an Alt-Svc
header field from the origin. For these clients, the operator controls
HTTP/3 only through whether its servers answer QUIC.

## Cost

Against a server that does not answer, an optimistic attempt costs one
handshake flight. That is one or more UDP datagrams of at least 1200
bytes each. A ClientHello with a post-quantum hybrid key share, such as
X25519MLKEM768 {{ECDHE-MLKEM}}, does not fit into one datagram, so the
flight is two datagrams, about 2.4 kilobytes. The client sends this
once per connection establishment to an origin without a signal, unless
it remembers failed attempts.

Against a server that answers QUIC, the optimistic attempt is an
ordinary QUIC connection attempt, with an extra TCP connection attempt
running in parallel, as with any HTTP/3 attempt that races TCP.

## Networks

Networks that block UDP cause the optimistic attempt to fail. The TCP
attempts proceed as without the optimistic attempt.

Some firewalls and intrusion detection systems might treat QUIC traffic
to servers that never offered QUIC as unusual. The traffic is bounded
to one flight per connection establishment.


# Security Considerations {#security}

An optimistic attempt does not change how a client authenticates the
server. The client validates the server certificate as for any HTTP/3
connection, and only a server that holds a certificate for the origin
is authoritative for it ({{Section 3.1 of HTTP3}}).

An optimistic attempt does not weaken the TCP attempts, which run as
they would without it. An attacker that blocks or drops the optimistic
attempt leaves the client where it would be without this document.

An attacker that can inject packets can take the attempt out of
single-flight mode, for example with a forged Version Negotiation
packet. The attempt then continues as an ordinary QUIC connection
attempt, which costs the client its normal handshake retransmissions,
but no more. The protections against version downgrade in {{QUIC}} and
{{QUIC-VN}} still apply.

An attacker that can forge ICMP messages can make the client abandon
the attempt early, which also leaves the client on TCP.

A client sends an optimistic attempt to the address it resolved for the
origin. An attacker that controls the DNS for a name, and can make a
client connect to that name, can direct a handshake flight at any
address. The same attacker can already do this, with retransmissions,
by publishing an HTTPS record that lists "h3". Optimistic QUIC sends
less, because it never retransmits.

As with any connection attempt in {{HEV3}}, the client MUST NOT reuse
key shares, connection IDs or Initial packets across the optimistic
attempt and other attempts.


# Privacy Considerations {#privacy}

The Initial packets of a QUIC connection are protected with keys that
any observer can derive ({{Section 5.2 of QUIC-TLS}}). The optimistic
attempt therefore exposes the same information as a TLS ClientHello
over TCP, such as the server name, to the same observers.

The optimistic attempt goes to an address that the client would
contact anyway over TCP. It does not tell an observer about any
destination it would not otherwise learn about.

An observer can tell that a client implements Optimistic QUIC, because
the client sends QUIC to servers that never advertised it. This adds to
what an observer can learn about the client software.

State about failed optimistic attempts, if a client keeps it, reveals
which origins a client has visited. It is handled as described in
{{outcome}}.


# Implementation Status

**RFC Editor's note:** Please remove this section prior to publication.

This section records the status of known implementations, as described
in {{IMPL-STATUS}}.

Firefox implements Optimistic QUIC behind a preference that is off by
default {{FF-1914201}}. The implementation spans three components:

* neqo, Firefox's QUIC implementation, adds an option for a single
  handshake flight. A client with this option closes the connection,
  without sending anything, when the first PTO expires before it has
  received any packet {{NEQO-4401}}.

* happy-eyeballs, Firefox's implementation of {{HEV3}}, adds one
  optimistic HTTP/3 attempt when there is no Alt-Svc entry and no
  ServiceMode HTTPS record. The attempt goes to the first address of
  the preferred address family and does not delay other attempts
  {{HE-167}}.

* Firefox itself counts the outcome of every HTTP/3 attempt by its
  signal. A failed optimistic attempt does not exclude HTTP/3 for the
  origin.

At the time of writing, these changes are under review.


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Precedent: HTTPS by Default {#https-precedent}

The web made a change like this one when it moved from HTTP to HTTPS.
At first, origins opted in to HTTPS, with redirects and with HTTP Strict
Transport Security {{HSTS}}. Later, browsers tried HTTPS first, and an
origin opted out by not offering it.

| Year | Step | HTTPS share of page loads |
|:-----|:-----|:--------------------------|
| 2015 | Let's Encrypt starts issuing free certificates {{LE-2016}} | 39.5% (Firefox, December 2015) {{LE-2016}} |
| 2018 | Chrome 68 marks all HTTP sites as "not secure" {{CHROME-68}} | |
| 2020 | | 95% to 99% (Chrome) {{CHROME-154}} |
| 2021 | Chrome 90 uses HTTPS by default for addresses typed into the address bar {{CHROME-90}} | |
| 2023 | Chrome 115 upgrades main-frame navigations to HTTPS, with fallback to HTTP {{CHROME-115}} | |
| 2025 | Firefox 136 upgrades page loads to HTTPS by default, with fallback to HTTP {{FIREFOX-136}} | |
| 2026 | Chrome 154 asks before loading HTTP sites {{CHROME-154}} | 89% (Firefox desktop) {{FF-IETF126}} |
{: title="Steps towards HTTPS by default"}

Browsers waited for a high HTTPS share before they tried HTTPS first.
In Firefox Release, HTTP/3 carried between 30% and 34% of HTTP
responses in versions 157 to 160 {{FF-H3-SHARE}}, close to the HTTPS
share of 2015. Unlike the upgrades to HTTPS, Optimistic QUIC does not
change the origin or the security of a connection, only its transport,
and it races TCP instead of replacing it. A failed attempt therefore
does not delay the connection, which allows clients to deploy it at a
lower HTTP/3 share.


# Open Questions
{:numbered="false"}

* Should a client that succeeded with an optimistic attempt remember
  that the origin supports HTTP/3, as if it had received an Alt-Svc
  header field? This would save attempts over TCP, but would treat the
  absence of a signal as a signal.

* Should clients remember failed attempts, and for how long?

* Alt-Svc has no dedicated way to say that an origin does not want
  HTTP/3. Is an Alt-Svc header field that lists only other protocols
  enough, or does this need a new parameter?

* Should a client abandon an optimistic attempt when an HTTPS record
  without "h3" arrives after the attempt started?

* Should the exemption from the Connection Attempt Delay be specified
  here, or in {{HEV3}}?

* Is one optimistic attempt per connection establishment right, or
  should a client try one address per address family?

* Does Optimistic QUIC apply beyond HTTP, to other application
  protocols over QUIC?


# Acknowledgments
{:numbered="false"}

Ben Schwartz raised the concern about gradual deployment of HTTP/3 at
IETF 127. Martin Thomson reviewed the single handshake flight in neqo,
and Kershaw Chang reviewed the optimistic attempt in happy-eyeballs.
