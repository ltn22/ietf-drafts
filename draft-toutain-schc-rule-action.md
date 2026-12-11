---
title: "Actions for Static Context Header Compression (SCHC) Rules"
abbrev: "SCHC Rule Action"
docname: draft-toutain-schc-rule-action-00
category: std
ipr: trust200902
submissiontype: IETF
v: 3
area: "Internet"
workgroup: "schc Working Group"
keyword:
 - SCHC
 - Rule
 - Action
 - Proxy
date:

author:
 -
    ins: L. Toutain
    name: Laurent Toutain
    org: "IMT Atlantique"
    street: "2 rue de la Chataigneraie CS 17607"
    city: "Cesson-Sevigne Cedex"
    code: "35576"
    country: "France"
    email: laurent.toutain@imt-atlantique.fr
 -
    ins: A. Minaburo
    name: Ana Minaburo
    org: "Consultant"
    country: "France"
    email: anaminaburo@gmail.com

normative:
  I-D.toutain-schc-rfc9363bis:
  RFC2119:
  RFC4443:
  RFC8174:
  RFC8724:

informative:
  I-D.ietf-schc-icmpv6-compression:
  I-D.toutain-schc-coreconf-management:

--- abstract

In the SCHC framework, selecting a compression Rule triggers the
compression of the packet, and the best compression result is sent to
the other end. This document introduces the Rule Action, which extends
this behavior: after the matching phase, when a Rule is selected, the
packet is handed over to a local process named by the Action. Depending
on the Action, the compression is either stopped, or continues and the
SCHC Packet is still sent. An Action can be used to answer on behalf of
a Device, for instance a ping proxy where the SCHC Core answers ICMPv6
Echo Requests, or to trigger Rule management functions.

--- middle

# Introduction {#introduction}

In SCHC {{RFC8724}}, the compression is composed of several phases:

* the matching phase, where the Target Values of a Rule are compared to
  the Field Values of the packet through the Matching Operators;
* if all the fields of the Rule match the fields of the packet, the Rule
  is selected, and its Compression/Decompression Actions (CDAs) produce
  a SCHC Packet;
* among all the SCHC Packets produced, the sender chooses the best one,
  which is generally the shortest one.

The motivation of the Action is to add a treatment once the matching
phase has selected the Rule. Depending on the result of the Action,
either the Action issues a residue, which becomes a candidate to be sent
to the other end, or the treatment of the Action is just performed and
nothing is sent.

The Action can be used, for example, to proxy a treatment in the SCHC
Core on behalf of the Device. The ping proxy, specified in
{{I-D.ietf-schc-icmpv6-compression}}, is such an example: the SCHC Core
replies to the ICMPv6 {{RFC4443}} Echo Requests sent to the Device when
certain conditions are met, for instance when the Device has sent SCHC
Packets during a period of time. The Echo Request and the Echo Reply
then do not cross the constrained link.

The Action can also be used during Rule management procedures
{{I-D.toutain-schc-coreconf-management}}. For instance, a more generic
Rule, ignoring the application address and port, can trigger the
creation of a more specific Rule, which sets these values.

# Requirements Language

{::boilerplate bcp14-tagged}

# Terminology {#terminology}

This document reuses the terminology of {{RFC8724}}.

Rule Action:
: The process applied to a packet that matches a compression Rule. The
  Action applies to the Rule as a whole, and not to a single entry.

# Rule Action {#action}

A compression Rule MAY include an Action. Once a Rule matches the packet, 
the packet is handed over
to the process named by its Action.

The default Action is `action-forward`: the packet is compressed and the
SCHC Packet is sent to the lower layer, as specified in {{RFC8724}}. A
Rule without an Action therefore behaves as in {{RFC8724}}.

The other Actions fall into two categories:

* Some Actions block the compression phase: the packet is processed
  locally and nothing is sent to the other end. The Rule is then only
  used for the selection, the Compression/Decompression Actions of its
  entries do not matter, and they SHOULD be set to `not-sent`.
  `action-proxy-ping` ({{proxy-ping}}) belongs to this category.

* Other Actions issue a residue, which is sent to the other end in
  the SCHC Packet, as specified in {{RFC8724}}.

The definition of an Action MUST state to which category it belongs.

The compression process MUST check all the Rules that carry a Rule
Action, so that the Rule Actions of all the matching Rules are applied.
When the Rule Actions issue a residue, including `action-forward`, each
of these Rules produces a SCHC Packet, and only one of them is sent to
the other end, generally the shortest one (see {{introduction}}).

## Action Arguments {#action-arguments}

An Action may take arguments. They are viewed as a list of values, each
built like a Target Value, as for the arguments of the Matching
Operators and of the Compression/Decompression Actions
{{I-D.toutain-schc-rfc9363bis}}. `action-forward` takes no argument.

# Examples {#examples}

The Actions of this section are only examples. Each of them has to be
specified in the document that defines its YANG identity, with its
arguments and its behavior.

## Ping Proxy {#proxy-ping}

The Action `action-proxy-ping` is an example of an Action that blocks
the compression phase: the SCHC Core answers the ICMPv6 Echo Request on
behalf of the Device, and nothing is sent on the constrained link. Its
specification, with its argument and an example of Rule, is in
{{I-D.ietf-schc-icmpv6-compression}}.

## Rule Management {#rule-management}

An Action can trigger a Rule management procedure
{{I-D.toutain-schc-coreconf-management}}. For instance, an `origin` Rule
that ignores the application address and port carries an Action which,
when the Rule matches a packet, creates a more specific Rule setting
these values, so that the next packets of the flow are compressed more
efficiently. This Action issues a residue: the packet itself is
compressed with the generic Rule and sent to the other end. The created
Rule does not include an Action (see {{security-considerations}}).

# YANG Data Model Extensions {#yang}

The complete YANG module, including the leaves and identities listed
below, is found in {{I-D.toutain-schc-rfc9363bis}}. This section only
lists the elements related to this document.

The Action applies to the Rule as a whole, not to one of its entries.
The compression Rule therefore gets two new elements:

* `action`: an identityref to `action-type`, defaulting to
  `action-forward`. Being optional and defaulted, a Rule that does not
  include it behaves exactly as in {{RFC8724}}.
* `action-value`: the arguments of the Action, a list based on the
  Target Value structure.

The corresponding identities are:

* `action-base-type`: base identity for the Action applied to a packet
  matching a compression Rule.
* `action-forward`: the default, where the packet is handed over to the
  lower layer, as specified in {{RFC8724}}.
* `action-proxy-ping`: the packet is processed locally by a ping proxy,
  which answers the Echo Request on behalf of the Device. It is
  specified in {{I-D.ietf-schc-icmpv6-compression}}.

# Security Considerations {#security-considerations}

An Action makes the SCHC Core process packets on behalf of a Device.
For instance, a ping proxy answers on behalf of a Device that may be
unreachable or switched off. The security considerations of an Action
are given with its specification.

An Action can protect a constrained link, since the packets it handles
do not cross it, as the ping proxy does with the Echo Requests. But
these packets are processed locally, and an attacker sending many of
them can saturate the CPU of the SCHC Core, which may therefore need to
rate-limit the packets handled by an Action.

If Rule management {{I-D.toutain-schc-coreconf-management}} could define
an Action, it could add an Action that blocks the traffic and creates a
black hole. An Action could also be used to redirect critical traffic to
another equipment.

To avoid these attacks, Actions only apply to Rules whose status
is `origin` {{I-D.toutain-schc-coreconf-management}}, which belong to
the initial Set of Rules provisioned before the SCHC instance starts.
Management cannot modify these Rules, and therefore cannot add, change
or remove their Action. A Rule created or derived by management does
not include an Action.

Rule management can also be used to saturate the memory of a Device: an
attacker creating several traffic patterns may trigger the creation of
many specific Rules. The Device MUST limit the number of Rules created
by management and refuse the creation of new ones beyond this limit, so
that the `origin` Rules, which are provisioned, are never evicted. When
the limit is reached, the traffic is still handled by the more generic
`origin` Rules, with a lower compression efficiency but without
interruption. The attack therefore degrades the efficiency, not the
connectivity, and the reset of the Set of Rules, which only keeps the
`origin` Rules {{I-D.toutain-schc-coreconf-management}}, restores the
initial state. A SCHC Core SHOULD create Rules only from the traffic
sent by the Device, bound the number of Rules derived from an `origin`
Rule, rate-limit the creations, and delete Rules which are no longer
used.

# IANA Considerations {#iana-considerations}

This document has no IANA actions.

--- back

<!--
# Changes {#changes}

* Initial version. The Rule Action and the ping proxy example come
  from the "Device is pinged" section of
  {{I-D.ietf-schc-icmpv6-compression}}, since the Action is not
  specific to ICMPv6. The Action is described independently of ICMPv6
  ({{action}}), with its arguments ({{action-arguments}}).
* Authors: added Ana Minaburo as co-author.
* Abstract, {{introduction}}, {{action}}: an Action no longer always
  replaces the compression. Some Actions block the compression phase,
  others issue a residue, which is sent to the other end.
* {{action}}: the first paragraph states that the packet is handed over
  to the Action once a Rule matches it, instead of once the Rule is
  selected.
* {{action}}: when several Rules match the packet, the Actions of all
  these Rules are applied, and the residues issued by the Actions take
  part in the selection process, so that only one residue is sent to the
  other end.
* {{introduction}}: added a paragraph on the use of the Action during
  Rule management procedures, where a generic Rule ignoring the
  application address and port triggers the creation of a more specific
  Rule setting these values.
* {{introduction}}: the last paragraph presents the Action as a way to
  proxy a treatment in the SCHC Core on behalf of the Device, the ping
  proxy replying to the Echo Requests when certain conditions are met,
  for instance when the Device has sent SCHC Packets during a period of
  time.
* {{introduction}}: the second paragraph now states the motivation of
  the Action, a treatment added once the matching phase has selected
  the Rule, which either issues a residue sent to the other end, or is
  just performed.
* Abstract: added that an Action can be used to answer on behalf of a
  Device, for instance a ping proxy, or to trigger Rule management
  functions.
* Abstract, {{proxy-ping}}, {{yang}}: the
  specification of `action-proxy-ping` (argument, example Rule,
  security) is moved back to {{I-D.ietf-schc-icmpv6-compression}}. This
  document only mentions the ping proxy.
* Removed the "Representation" section: how an Action is shown in a Rule
  is not defined by this document.
* Security Considerations: an Action can create a black hole or redirect
  critical traffic if management could define it. Actions only apply to
  `origin` Rules, which management cannot modify.
* Security Considerations: added the protection against the saturation
  of the memory of a Device by the creation of Rules (limit on the
  number of Rules, graceful degradation to the `origin` Rules, reset of
  the Set of Rules).
* Security Considerations: added that an Action can avoid saturating a
  constrained link but can saturate the CPU of the SCHC Core.
* {{acknowledgments}}: added, with the role of Claude in the writing of
  this document.
* {{examples}}: the section "Ping Proxy" becomes a section "Examples",
  of which the ping proxy is the first subsection ({{proxy-ping}}). Its
  introduction states that these Actions are only examples, to be
  specified in the documents that define their YANG identities.
* {{rule-management}}: new example, an Action of a generic `origin` Rule
  creating a more specific Rule, which sets the application address and
  port.
* {{security-considerations}}: the `origin` status refers to
  {{I-D.toutain-schc-coreconf-management}}, which defines it.
* {{acknowledgments}}: the support of the SCHC Chair from IMT Atlantique
  and Afnic is acknowledged.
* Abstract: the Action applies after the matching phase, when a Rule is
  selected, instead of referring only to the Matching Operators. The
  best compression result is sent to the other end.
* The concept is called Rule Action everywhere (Abstract,
  {{terminology}}, title of {{action}}), instead of Action of a Rule.
* {{introduction}}: the compression is described as several phases
  (matching, production of the SCHC Packets by the CDAs of the selected
  Rules, choice of the best SCHC Packet), instead of the two roles of a
  Rule.
* {{action}}: the compression process MUST check all the Rules that
  carry a Rule Action, so that the Rule Actions of all the matching
  Rules are applied. When several of them issue a residue, only one of
  the SCHC Packets produced is sent, generally the shortest one.
* Authors: email address of Ana Minaburo added.
-->

# Acknowledgments {#acknowledgments}
{:numbered="false"}

This work has been supported by the SCHC Chair from IMT Atlantique
and Afnic.

The authors thank Claude (Anthropic) for rewriting parts of this
document in more correct English, for drafting the Security
Considerations from the authors' ideas, and for checking the consistency
of this document with the ICMPv6 and the Rule management drafts.
