---
title: "Optimistic QUIC: Trying HTTP/3 First"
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
  CHROME-115:
    title: "Intent to Ship: HTTPS Upgrades"
    target: https://groups.google.com/a/chromium.org/g/blink-dev/c/cAS525en8XE
    author:
      - fullname: Chris Thompson
    date: 2023-05-24
  CHROME-154:
    title: "HTTPS by default"
    target: https://blog.google/security/https-by-defau/
    author:
      - org: Google
    date: 2025-10-28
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

Today, a client uses HTTP/3 only after a server advertises it. This
document describes a transition in which clients try HTTP/3 first,
without an advertisement, and servers that do not want HTTP/3 opt out.
The web made the same change for HTTPS. While few servers support
HTTP/3, clients use measures that keep the cost of a failed attempt
low.


--- middle

# Introduction

HTTP/3 {{HTTP3}} runs over QUIC {{QUIC}}, which runs over UDP. Earlier
versions of HTTP run over TCP. A client has to choose between the two
before it sends its first packet to a server.

Today, a client chooses QUIC only when the server has advertised
HTTP/3. A server advertises HTTP/3 in an Alt-Svc header field
{{ALTSVC}} or in an HTTPS record in the DNS {{SVCB}}. Without an
advertisement, the client uses TCP.

Most connections start without an advertisement. An Alt-Svc header
field arrives in a response, so it only helps later connections. An
HTTPS record helps the first connection, but few servers publish one,
and some clients cannot resolve them. In Firefox, 56% of connections
had no advertisement, and only 10% learned about HTTP/3 from an HTTPS
record {{FF-IETF127}}.

This costs time. A QUIC handshake takes one round trip. A TCP handshake
followed by a TLS handshake {{TLS}} takes two.

The web faced the same problem with HTTPS, and solved it in stages.
First, a site opted in to HTTPS, with HTTP Strict Transport Security
{{HSTS}} or an HTTPS record ({{Section 9.5 of SVCB}}). Then, once most
sites supported HTTPS, browsers tried HTTPS first and fell back to HTTP
{{CHROME-90}} {{CHROME-115}} {{FIREFOX-136}}. Today, browsers start to
ask before they load a site over HTTP at all {{CHROME-154}}.

This document applies the same plan to HTTP/3. In the end, a client
tries HTTP/3 first, and uses TCP only as a fallback. A server that does
not want HTTP/3 traffic opts out.

Most servers do not support QUIC yet. A client that tries HTTP/3 first
today would wait for many servers that never answer. This document
therefore also describes measures that keep the cost low during the
transition. For example, a client sends its first QUIC packets once and
does not retransmit them. Clients drop these measures as more servers
support HTTP/3.

This document does not change what a client does when it has an
advertisement. Connections through a proxy are out of scope.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms "preferred address family" and
"Connection Attempt Delay" from {{HEV3}}. It also uses these terms:

Advertisement:
: A valid Alt-Svc entry for the origin, or a ServiceMode HTTPS record
  for the origin. An advertisement lists the protocols that the origin
  supports. It might or might not list HTTP/3.

Optimistic attempt:
: A QUIC connection attempt for HTTP/3 that a client makes without an
  advertisement.


# Stages of the Transition

The transition has three stages, summarized in {{tab-stages}}.

| Stage | Without an advertisement, the client ... |
|:------|:-----------------------------------------|
| 1. Opt-in | uses TCP only. |
| 2. Transition | makes an optimistic attempt in parallel with TCP, with the measures in {{transition}}. |
| 3. HTTP/3 first | tries HTTP/3 first and falls back to TCP, as described in {{first}}. |
{: #tab-stages title="Stages of the transition"}

Stage 1 is the behavior before this document. Clients can move to
stage 2 now. A client moves to stage 3 once optimistic attempts
succeed often enough that waiting for QUIC before trying TCP rarely
delays a connection.

Each client decides when to move. This document does not set a
threshold. Clients can measure how often their optimistic attempts
succeed.

In every stage, a server opts out the same way ({{opt-out}}).


# HTTP/3 First {#first}

This section describes the end state, stage 3.

A client that has no advertisement for an "https" origin MAY act as if
the origin had advertised both HTTP/3 and HTTP over TCP. The client
then follows {{HEV3}} as it would for an HTTPS record that lists "h3"
and "h2". It attempts QUIC first, and starts a TCP attempt after the
Connection Attempt Delay.

The client sends the optimistic attempt to the origin's addresses, on
the same port as for TCP, with the "h3" ALPN token
({{Section 3.1 of HTTP3}}).

A server that does not support QUIC costs the client one Connection
Attempt Delay. This is acceptable once most servers support QUIC.


# Rules for Every Stage

These rules apply in stages 2 and 3.

A client that has an advertisement MUST NOT make an optimistic attempt.
It follows the advertisement instead. An advertisement without HTTP/3
tells the client that the origin does not want HTTP/3 traffic.

An HTTPS query that is still running, failed, or returned no record
does not count as an advertisement. A stale HTTPS record does count,
even if the client only uses it while it waits for a fresh one
{{OPTIMISTIC-DNS}}.

{{Section 6.3 of HEV3}} sometimes requires a client to wait for an
HTTPS record before it sends a TLS ClientHello. In that case, the
client also waits before it starts an optimistic attempt.

If an optimistic attempt fails, the client only learns that the server
did not answer this time. A client MUST NOT treat a failed optimistic
attempt as a reason to avoid HTTP/3 later. For example, the response
over TCP might carry an Alt-Svc header field that advertises HTTP/3.
The client then uses HTTP/3 as usual.

An HTTPS record that advertises HTTP/3 can arrive while an optimistic
attempt is still running. The client then also attempts HTTP/3 as the
record describes, because the record can point to another server or
port.


# Measures During the Transition {#transition}

This section describes stage 2. While few servers support QUIC, most
optimistic attempts fail. The measures in this section make a failed
attempt cheap, so that clients can start the transition now.

A client in stage 2 SHOULD apply all of these measures. It can drop
them one by one as it moves towards stage 3.

## Start in Parallel

The client starts the optimistic attempt together with its first TCP
attempt, instead of before it. The optimistic attempt does not count
when the client applies the Connection Attempt Delay of
{{Section 6 of HEV3}}, including its lower bound. Every TCP attempt
starts when it would start without the optimistic attempt.

A failed optimistic attempt therefore does not delay the connection.

That lower bound limits the rate of new attempts when a network loses
packets. An optimistic attempt with a single handshake flight
({{single-flight}}) does not need this protection, because it never
retransmits.

## One Attempt

The client makes at most one optimistic attempt per connection. It
sends it to the first address of the preferred address family, in the
order of {{Section 5 of HEV3}}.

This limits the cost when the server does not support QUIC.

## Single Handshake Flight {#single-flight}

The client sends its first flight of Initial packets once. Until the
server answers, it does not retransmit these packets, and it does not
send probe packets when the probe timeout (PTO) expires
({{Section 6.2 of QUIC-RECOVERY}}). If the first PTO expires before the
server answers, the client stops the attempt without sending anything
else.

A server that does not support QUIC therefore receives one flight and
nothing more. That is one or more UDP datagrams of at least 1200 bytes.
A ClientHello with a post-quantum key share such as X25519MLKEM768
{{ECDHE-MLKEM}} needs two datagrams, about 2.4 kilobytes in total.

Any QUIC packet from the server counts as an answer. This includes a
Version Negotiation packet and a Retry packet ({{QUIC}}). Such a packet
shows that the server supports QUIC. From then on, the attempt
continues like any other QUIC connection attempt, and the client
retransmits as usual.

## Remember Failures

The client can remember that an optimistic attempt to an origin got no
answer, and skip optimistic attempts to that origin for a while. This
saves further flights, but delays the use of HTTP/3 once the server
supports it.

Such state is subject to the rules for historical data in
{{Section 5.3 of HEV3}}.


# Operational Considerations

## Opting Out {#opt-out}

A server operator can keep clients from making optimistic attempts in
three ways:

* Publish an HTTPS record whose "alpn" parameter does not list "h3",
  such as:

  ~~~ dns
  example.com. 3600 IN HTTPS 1 . alpn=h2
  ~~~

* Send an Alt-Svc header field that does not list "h3".

* Not answer QUIC on the port of the origin.

In stage 3, the last option costs clients one Connection Attempt Delay.
Operators that do not support QUIC can avoid this with an
advertisement.

## Gradual Deployment

Operators often enable HTTP/3 for a small share of clients first, to
test it under a small load. Optimistic attempts take away some of this
control, because any client can reach a server that answers QUIC.

An operator can still advertise protocols without HTTP/3 to the clients
it does not want on HTTP/3. However, this does not reach clients that
cannot resolve HTTPS records and have not yet received an Alt-Svc
header field.


# Security Considerations

An optimistic attempt does not change how a client authenticates the
server. The client checks the server certificate as for any HTTP/3
connection ({{Section 3.1 of HTTP3}}).

An attacker that blocks an optimistic attempt leaves the client on TCP.
In stage 2, this is where the client would be without this document.
In stage 3, it costs the client one Connection Attempt Delay, as any
blocked QUIC attempt does in {{HEV3}}.

An attacker that controls the DNS for a name can point an optimistic
attempt at any address. The same attacker can already do this by
publishing an HTTPS record that advertises HTTP/3.


# Privacy Considerations

Anybody on the path can read the contents of QUIC Initial packets
({{Section 5.2 of QUIC-TLS}}). An optimistic attempt therefore reveals
the same information as a TLS ClientHello over TCP, such as the server
name.

An observer can tell that a client makes optimistic attempts, because
the client sends QUIC to servers that never advertised HTTP/3.

State about failed attempts reveals which origins a client visited. It
is handled like other historical data in {{Section 5.3 of HEV3}}.


# IANA Considerations

This document has no IANA actions.


# Implementation Status

**RFC Editor's note:** Please remove this section prior to publication.

This section follows {{IMPL-STATUS}}. Firefox implements stage 2 behind
a preference that is off by default, with all measures in
{{transition}} except remembering failures. The single handshake
flight is in neqo {{NEQO-4401}}, and the optimistic attempt is in
happy-eyeballs {{HE-167}}. Both are under review.


--- back

# Acknowledgments
{:numbered="false"}

Ben Schwartz raised the concern about gradual deployment. Martin
Thomson and Kershaw Chang reviewed the implementation.
