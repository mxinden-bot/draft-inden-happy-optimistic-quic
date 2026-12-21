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

Clients use HTTP/3 only after a server advertises it. This document
lets a client try HTTP/3 without such an advertisement, in parallel
with TCP. The client sends one QUIC handshake flight and gives up if
the server does not answer.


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

A client is allowed to try QUIC without an advertisement
({{Section 3.1 of HTTP3}}). The problem is servers that do not support
QUIC. They do not answer, and the client keeps retransmitting its
handshake to them.

This document defines a cheap way to try. The client starts a QUIC
connection and a TCP connection at the same time. It sends its first
QUIC packets once and does not retransmit them. If the server does not
answer in time, the client stops trying QUIC. The TCP connection
carries on as if the client had never tried QUIC. This document calls
such a QUIC connection attempt an optimistic attempt.

{{fig-unanswered}} shows an optimistic attempt to a server that does
not support QUIC.

~~~
Client                                        Server
  |                                              |
  |---- QUIC Initial --------------------------->|  (no answer)
  |---- TCP SYN -------------------------------->|
  |<--- TCP SYN-ACK -----------------------------|
  |---- TLS ClientHello ------------------------>|
  |                    ...                       |
  |                                              |
  | first probe timeout: stop the QUIC attempt   |
~~~
{: #fig-unanswered title="An optimistic attempt without an answer"}

A server that does not want HTTP/3 traffic can advertise its protocols
without HTTP/3, or not answer QUIC.

The web made a similar change for HTTPS. First, a site asked for HTTPS
with HTTP Strict Transport Security {{HSTS}}. Later, browsers tried
HTTPS first and fell back to HTTP {{CHROME-90}} {{FIREFOX-136}}.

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


# Client Behavior

This section describes when a client makes an optimistic attempt, how
it makes it, and what it does with the result.

## When to Attempt

A client MAY make an optimistic attempt when it connects to an "https"
origin and has no advertisement for that origin.

An HTTPS query that is still running, failed, or returned no record
does not count as an advertisement. A stale HTTPS record does count,
even if the client only uses it while it waits for a fresh one
{{OPTIMISTIC-DNS}}.

A client that has an advertisement MUST NOT make an optimistic attempt.
It follows the advertisement instead. An advertisement without HTTP/3
tells the client that the origin does not want HTTP/3 traffic.

A client MUST NOT make more than one optimistic attempt per connection.
This limits the cost to one handshake flight when the server does not
support QUIC.

## Starting the Attempt

The client sends the optimistic attempt to one address. It picks the
first address of the preferred address family, in the order of
{{Section 5 of HEV3}}. It uses the same port as for TCP, and the "h3"
ALPN token ({{Section 3.1 of HTTP3}}).

The client starts the optimistic attempt together with its first TCP
attempt. The optimistic attempt does not delay any TCP attempt. In
particular, it does not count when the client applies the Connection
Attempt Delay of {{Section 6 of HEV3}}, including its lower bound.

That lower bound limits the rate of new attempts when a network loses
packets. An optimistic attempt sends only one flight, so it does not
need this protection.

{{Section 6.3 of HEV3}} sometimes requires a client to wait for an
HTTPS record before it sends a TLS ClientHello. In that case, the
client also waits before it starts the optimistic attempt.

## One Handshake Flight

An optimistic attempt starts like any QUIC connection. The client sends
its first flight of Initial packets.

Until the server answers, the client MUST NOT retransmit these packets.
It also MUST NOT send probe packets when the probe timeout (PTO)
expires ({{Section 6.2 of QUIC-RECOVERY}}). A server that does not
support QUIC therefore receives one flight and nothing more.

If the first PTO expires before the server answers, the client stops
the attempt. It does not send a CONNECTION_CLOSE frame, because nobody
has answered.

Any QUIC packet from the server counts as an answer. This includes a
Version Negotiation packet and a Retry packet ({{QUIC}}). Such a packet
shows that the server supports QUIC. From then on, the attempt
continues like any other QUIC connection attempt, and the client
retransmits as usual. The same applies to a new connection that the
client starts after Version Negotiation.

## After the Attempt

If the optimistic attempt connects first, the client uses it, like any
winning attempt in {{HEV3}}.

If the optimistic attempt fails, the client only learns that the server
did not answer this time. A client MUST NOT treat a failed optimistic
attempt as a reason to avoid HTTP/3 later. For example, the response
over TCP might carry an Alt-Svc header field that advertises HTTP/3.
The client then uses HTTP/3 as usual.

An HTTPS record that advertises HTTP/3 can arrive while the optimistic
attempt is still running. The client then also attempts HTTP/3 as the
record describes, because the record can point to another server or
port.


# Operational Considerations

## Opting Out

A server operator can keep clients from making optimistic attempts in
three ways:

* Publish an HTTPS record whose "alpn" parameter does not list "h3",
  such as:

  ~~~ dns
  example.com. 3600 IN HTTPS 1 . alpn=h2
  ~~~

* Send an Alt-Svc header field that does not list "h3".

* Not answer QUIC on the port of the origin.

## Gradual Deployment

Operators often enable HTTP/3 for a small share of clients first, to
test it under a small load. Optimistic attempts take away some of this
control, because any client can now reach a server that answers QUIC.

An operator can still advertise protocols without HTTP/3 to the clients
it does not want on HTTP/3. However, this does not reach clients that
cannot resolve HTTPS records and have not yet received an Alt-Svc
header field.

## Cost

An optimistic attempt to a server that does not support QUIC costs one
handshake flight. That is one or more UDP datagrams of at least 1200
bytes. A ClientHello with a post-quantum key share such as
X25519MLKEM768 {{ECDHE-MLKEM}} needs two datagrams, about 2.4 kilobytes
in total.


# Security Considerations

An optimistic attempt does not change how a client authenticates the
server. The client checks the server certificate as for any HTTP/3
connection ({{Section 3.1 of HTTP3}}).

An optimistic attempt does not weaken the TCP attempts. An attacker
that blocks it leaves the client on TCP, where it would be without this
document.

An attacker that can inject a packet, such as a Version Negotiation
packet, can make the client treat the attempt as answered. The attempt
then costs as much as any QUIC connection attempt, but no more.

An attacker that controls the DNS for a name can point an optimistic
attempt at any address. The same attacker can already do this, with
retransmissions, by publishing an HTTPS record that advertises HTTP/3.


# Privacy Considerations

Anybody on the path can read the contents of QUIC Initial packets
({{Section 5.2 of QUIC-TLS}}). An optimistic attempt therefore reveals
the same information as a TLS ClientHello over TCP, such as the server
name.

An observer can tell that a client makes optimistic attempts, because
the client sends QUIC to servers that never advertised HTTP/3.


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
