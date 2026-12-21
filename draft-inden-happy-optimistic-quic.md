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
  QUIC-RECOVERY: RFC9002
  HTTP3: RFC9114
  ALTSVC: RFC7838
  SVCB: RFC9460
  HEV3: I-D.ietf-happy-happyeyeballs-v3

informative:
  QUIC-TLS: RFC9001
  TLS: RFC8446
  HSTS: RFC6797
  ECDHE-MLKEM: I-D.ietf-tls-ecdhe-mlkem
  OPTIMISTIC-DNS: I-D.gakiwate-dnsop-optimistic-dns
  IMPL-STATUS: RFC7942

  FF-IETF127:
    title: "Happy Eyeballs v3 in Firefox: update since IETF 126"
    target: https://datatracker.ietf.org/meeting/127/materials/slides-127-happy-firefox-partial-rollout-report-01
    author:
      - fullname: Max Inden
    date: 2026-11-16
  CHROME-90:
    title: "A safer default for navigation: HTTPS"
    target: https://blog.chromium.org/2021/03/a-safer-default-for-navigation-https.html
    author:
      - org: Google
    date: 2021-03-23
  FIREFOX-136:
    title: "Firefox 136.0 Release Notes"
    target: https://www.mozilla.org/en-US/firefox/136.0/releasenotes/
    author:
      - org: Mozilla
    date: 2025-03-04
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

--- abstract

A client that has no signal that an origin supports HTTP/3 uses TCP to
connect to it. This document describes how a client can also attempt
HTTP/3 in that case, in parallel with TCP. The attempt sends one
handshake flight and stops if the server does not answer, which limits
the cost when the server does not support QUIC.


--- middle

# Introduction

A client that connects to an "https" origin has to choose between
HTTP/3 {{HTTP3}} over QUIC and earlier versions of HTTP over TCP. It
learns that an origin supports HTTP/3 from an Alt-Svc header field
{{ALTSVC}} or from an HTTPS record {{SVCB}}. Without either, the client
uses TCP.

Most connections have no such signal. In one measurement, 56% of
connections that Firefox made had none, and only 10% learned about
HTTP/3 from an HTTPS record before connecting {{FF-IETF127}}. An
Alt-Svc header field only helps after a first connection over TCP. A
QUIC handshake takes one round trip, while TCP with TLS {{TLS}} takes
two, so the first connection is slower than it needs to be.

{{Section 3.1 of HTTP3}} allows a client to try QUIC without a signal.
However, a client that tries QUIC with every server retransmits its
handshake to servers that never answer.

This document defines optimistic attempts, which limit that cost. A
client attempts HTTP/3 alongside its TCP attempts. It sends one handshake flight and does not retransmit it.
If the server does not answer before the first probe timeout, the
client abandons the attempt. The TCP attempts are not affected, so a
failed attempt does not delay the connection.

An origin that does not want HTTP/3 opts out by advertising its
protocols without HTTP/3, or by not answering QUIC.

Browsers made a similar change for HTTPS. At first, a site opted in to
HTTPS with HTTP Strict Transport Security {{HSTS}}. Later, browsers
tried HTTPS first and fell back to HTTP {{CHROME-90}} {{FIREFOX-136}}.

This document does not change how a client uses a signal. Connections
through a proxy are out of scope.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses terms from {{HEV3}}.

Signal:
: A valid Alt-Svc entry for the origin, or a ServiceMode HTTPS record
  for the origin. A signal might or might not list HTTP/3.

Optimistic attempt:
: An HTTP/3 connection attempt that a client makes without a signal.


# Client Behavior

## Conditions

A client MAY make an optimistic attempt to an "https" origin for which
it has no signal.

A pending, failed, or negative HTTPS query is not a signal. A stale
HTTPS record that a client uses while it waits for a fresh one
{{OPTIMISTIC-DNS}} is a signal.

A client MUST NOT make an optimistic attempt if it has a signal. A
signal that does not list HTTP/3 means that the origin has opted out.

A client MUST NOT make more than one optimistic attempt for each
connection that it establishes. This limits the cost to one flight when
the server does not speak QUIC.

## Starting the Attempt

The client makes the optimistic attempt to the first address of the
preferred address family, sorted as in {{Section 5 of HEV3}}. It uses
the port of the origin and the "h3" ALPN token, as in
{{Section 3.1 of HTTP3}}.

The client starts the optimistic attempt at the same time as the first
TCP attempt. The optimistic attempt does not count as an attempt when
the client applies the Connection Attempt Delay or its lower bound
({{Section 6 of HEV3}}). Every other attempt starts when it would start
without the optimistic attempt.

That lower bound protects against congestion collapse. An optimistic
attempt does not add to this risk, because it never retransmits.

If the client has to wait for an HTTPS record before it sends a TLS
ClientHello ({{Section 6.3 of HEV3}}), it also waits before it starts
the optimistic attempt.

## Single Handshake Flight

The client sends its first flight of Initial packets as for any QUIC
connection. Until the server answers, the client MUST NOT retransmit
these packets, and it MUST NOT send probe packets when the probe
timeout (PTO) expires ({{Section 6.2 of QUIC-RECOVERY}}).

If the first PTO expires before the server answers, the client
abandons the attempt. It does not send a CONNECTION_CLOSE frame,
because the server has not answered.

Any packet from the server for the connection counts as an answer,
including Version Negotiation and Retry packets ({{QUIC}}). The packet
shows that the server speaks QUIC. From then on, the attempt continues
as an ordinary QUIC connection attempt, with the usual loss recovery.
If the client starts a new connection after Version Negotiation, that
connection is an ordinary QUIC connection attempt too.

## Outcome

If the optimistic attempt succeeds first, the client uses it, as with
any attempt in {{HEV3}}.

If the optimistic attempt fails, the client only learns that the
server did not answer at that time. A client MUST NOT let a failed
optimistic attempt prevent HTTP/3 attempts that a later signal asks
for, such as an Alt-Svc header field in a response over TCP. A server
that did not answer once might answer later.

If an HTTPS record that lists HTTP/3 arrives after the optimistic
attempt started, the client attempts HTTP/3 as the record describes.
The record can name a different target or port, so the optimistic
attempt does not replace these attempts.


# Operational Considerations

An operator that does not want clients to attempt HTTP/3 can:

* publish an HTTPS record whose "alpn" parameter does not include "h3",
  such as:

  ~~~ dns
  example.com. 3600 IN HTTPS 1 . alpn=h2
  ~~~

* send an Alt-Svc header field that does not list "h3"; or

* not answer QUIC on the port of the origin.

A server that does not answer costs the client one flight. That is one
or more UDP datagrams of at least 1200 bytes. With a post-quantum key
share such as X25519MLKEM768 {{ECDHE-MLKEM}}, the flight is two
datagrams, about 2.4 kilobytes.

Operators often deploy HTTP/3 to a small share of clients first. With
optimistic attempts, any client can reach a server that answers QUIC.
An operator keeps control by advertising protocols without HTTP/3 to
the clients that it does not want on HTTP/3. However, this does not
reach clients that cannot resolve HTTPS records and have not received
an Alt-Svc header field.


# Security Considerations

The client authenticates the server as for any HTTP/3 connection
({{Section 3.1 of HTTP3}}). The TCP attempts run as they would without
the optimistic attempt. An attacker that blocks the optimistic attempt
leaves the client on TCP.

An attacker that can inject a packet, such as a Version Negotiation
packet, can turn the optimistic attempt into an ordinary QUIC
connection attempt. The attempt then costs as much as any QUIC
connection attempt, but no more.

An attacker that controls the DNS for a name can direct an optimistic
attempt at any address. The same attacker can already do this, with
retransmissions, by publishing an HTTPS record that lists "h3".


# Privacy Considerations

Initial packets are protected with keys that any observer can derive
({{Section 5.2 of QUIC-TLS}}). An optimistic attempt therefore reveals
the same information, such as the server name, as a TLS ClientHello
over TCP.

An observer can tell that a client makes optimistic attempts, because
it sends QUIC to servers that never advertised it.


# IANA Considerations

This document has no IANA actions.


# Implementation Status

**RFC Editor's note:** Please remove this section prior to publication.

This section follows {{IMPL-STATUS}}. Firefox implements optimistic
attempts behind a preference that is off by default. The single
handshake flight is in neqo {{NEQO-4401}}, and the optimistic attempt
is in happy-eyeballs {{HE-167}}. Both are under review.


--- back

# Acknowledgments
{:numbered="false"}

Ben Schwartz raised the concern about gradual deployment. Martin
Thomson and Kershaw Chang reviewed the implementation.
