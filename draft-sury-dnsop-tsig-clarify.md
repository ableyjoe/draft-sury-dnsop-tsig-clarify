---
title: "Handling Verification Failures of TSIG-Signed DNS Messages"
#abbrev: "TODO - Abbreviation"
category: std

docname: draft-sury-dnsop-tsig-clarify-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - transaction signatures
 - tsig
 - dns
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "ableyjoe/draft-sury-dnsop-tsig-clarify"
  latest: "https://ableyjoe.github.io/draft-sury-dnsop-tsig-clarify/draft-sury-dnsop-tsig-clarify.html"
updates: RFC8945

author:
 -
    fullname: Ondrej Sury
    organization: ISC
    email: ondrej@isc.org
 -
    fullname: Joe Abley
    organization: Cloudflare
    email: jabley@cloudflare.com

normative:

informative:

--- abstract

Transaction Signatures (TSIG) provide a standard mechanism to sign
DNS messages, so that the authenticity of messages can be verified
by the system that receives them. This document updates RFC 8945 to
change the behaviour of a client that receives a response that it
cannot authenticate. Such a client no longer waits for another
response, but instead treats the transaction as having failed.

--- middle

# Introduction

Transaction Signatures are specified in {{!RFC8945}} and provide
a mechanism for transaction-level authentication of DNS messages
using shared secrets and one-way hash functions. They can be used to
authenticate messages exchanged between DNS clients and servers,
e.g. in cases where message integrity and authorisation are important,
such as DNS Update {{?RFC2136}} and the DNS Zone Transfer Protocol
{{?RFC5936}}.

{{!RFC8945}} recommends that a client that receives a response that
fails verification continue to wait for a signed response until the
request times out. This document replaces that recommendation, for
the reasons described in {{processing}}.

# Terminology

{::boilerplate bcp14-tagged}

This document assumes familiarity with terminology specific to the
Domain Name System (DNS) as described in {{!RFC9499}}.

# Processing of Signed Responses {#processing}

The processing of a signed response by a DNS client is described
in {{Section 5.4 of !RFC8945}}, which includes the following in the
case of signed messages that fail verification:

<!-- The BCP 14 keywords in the following quotation are requirements of
RFC 8945, not of this document, and are untagged on purpose. The first
letter of each is written as a character reference in the markdown source
so that kramdown-rfc does not tag it. -->

> Regardless of the RCODE, a message containing a TSIG RR that is
> unsigned as specified in Section 5.3.2 or that fails verification
> &#83;HOULD NOT be considered an acceptable response, as it may have
> been spoofed or manipulated. Instead, the client &#83;HOULD log an
> error and continue to wait for a signed response until the request
> times out.

There are basically two scenarios in which such a message can be
received by a client. Either the server is misconfigured or the client
is under attack.

If we assume that such a response has been sent by a misconfigured
server, e.g. a server that doesn't have the correct TSIG keys or isn't
configured to use TSIG keys to sign messages to this particular client,
then no amount of waiting will allow the DNS communication to recover,
as the server will never send a correct message back. A server that is
not configured to use TSIG at all might send a response with no TSIG RR.
{{Section 5.4 of !RFC8945}} requires a client that expects a TSIG RR to
discard such a response, but does not say whether the client should
continue to wait.

If we assume that such a response is malicious, then the possible
attacks can be categorised as on-path or off-path.

In the case of an off-path attack, the attacker has correctly guessed
parameters such as source port and query ID. Continuing to wait allows
the attacker to continue sending responses, each of which the client
has to process, while the client holds state for the request. In the
case of an on-path attack, an attacker that is able to block messages
can prevent a valid response from ever reaching the client, and there is
even less value in waiting for one.

Waiting is useful only if a valid response arrives after one that cannot
be authenticated. This document takes the view that this benefit does
not justify the cost of waiting in all the other cases. The consequences
of that choice are discussed in {{security}}.

# Updates to RFC 8945 {#updates}

This document changes the behaviour specified in {{Section 5.4 of
!RFC8945}} for a client that expects to see a TSIG RR in a response. The
new behaviour applies when the client receives a response that matches
an outstanding request, and that response:

- contains no TSIG RR, except where {{Section 5.3.1 of !RFC8945}}
  requires the client to accept a message without one;

- contains a TSIG RR that is unsigned, as specified in {{Section 5.3.2
  of !RFC8945}}; or

- contains a TSIG RR that fails verification.

The client MUST NOT consider such a response to be acceptable, MUST NOT
continue to wait for another response to the same request, and MUST treat
the transaction as having failed. The client SHOULD log an error.

This does not prevent a client from handling a TSIG error as described
in Sections 5.4.1 to 5.4.4 of {{!RFC8945}}, or from trying again. Any
retry is a new request, and can be sent to the same server or to a
different one.

This document replaces the final paragraph of the introductory text of
{{Section 5.4 of !RFC8945}}, which is quoted in {{processing}}. It also
replaces the recommendation in {{Section 10 of !RFC8945}} to continue to
wait for a signed response until the request times out.

# Security Considerations {#security}

A client that follows this document stops waiting as soon as it receives
a response that it cannot authenticate. This limits the time for which a
misconfigured server or an attacker can cause the client to hold state
for a request, and the number of responses that the client has to process
for it.

The cost is that a single forged response can cause a transaction to
fail, where a client that continued to wait might have gone on to receive
a valid response. An off-path attacker has to guess the parameters that
the client uses to match a response to a request, such as source port and
query ID. An on-path attacker that can observe requests and inject
responses does not have to guess, and can cause a transaction to fail
even if it is not able to block the valid response.

In both cases the result is a denial of service. The change does not make
it easier for an attacker to have a forged response accepted, since that
still requires a valid Message Authentication Code (MAC).

# IANA Considerations

This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

- Vitaly Simonovich for reporting this responsibly to BIND 9

Claude Code (Claude Opus 5.6, Anthropic) was used to review this document,
to check its statements about other documents, and to propose changes to
the text. The authors reviewed the final text and are responsible for
its content.
