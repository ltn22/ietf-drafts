---
title: "A RESTCONF/CORECONF Gateway"
abbrev: "RESTCONF-CORECONF Gateway"
docname: draft-toutain-core-restconf-coreconf-gateway-00
category: std
ipr: trust200902
submissiontype: IETF
v: 3
area: "Applications and Real-Time"
workgroup: "core Working Group"
keyword:
 - RESTCONF
 - CORECONF
 - YANG
 - Gateway
date:

author:
 -
    ins: J. A. Fernandez
    name: Javier A. Fernandez
    org: "IMT Atlantique"
    street: "2 rue de la Chataigneraie CS 17607"
    city: "Cesson-Sevigne Cedex"
    code: "35576"
    country: "France"
    email: javier-alejandro.fernandez@imt-atlantique.fr
 -
    ins: L. Toutain
    name: Laurent Toutain
    org: "IMT Atlantique"
    street: "2 rue de la Chataigneraie CS 17607"
    city: "Cesson-Sevigne Cedex"
    code: "35576"
    country: "France"
    email: laurent.toutain@imt-atlantique.fr

normative:
  RFC7950:
  I-D.ietf-core-comi:
  I-D.toutain-core-sid-extension:
  RFC2119:
  RFC7252:
  RFC8040:
  RFC7641:
  RFC8132:
  RFC8174:
  RFC9254:
  RFC9595:

informative:
  RFC8340:
  RFC3986:
  RFC7951:
  RFC8525:
  RFC8342:
  RFC4648:
  I-D.toutain-t2trg-coreconf-m2m:
  RFC6690:
  RFC5234:
  RFC9423:
  I-D.ietf-core-yang-library:
  RFC7317:
  I-D.toutain-core-sid-encoding:

--- abstract

This document describes a gateway between RESTCONF and CORECONF. The
gateway is a simple proxy that converts the RESTCONF requests into
CORECONF FETCH and iPATCH requests, so that constrained devices can be
managed with RESTCONF tools.

--- middle

# Introduction {#introduction}

CORECONF {{I-D.ietf-core-comi}} brings the YANG data modeling language
to constrained devices. To fit the limited resources of these devices,
it relies on a compact datastore: YANG identifiers are replaced by
numeric SIDs {{RFC9595}}, the data are encoded in CBOR {{RFC9254}}, and
they are manipulated through a CoAP {{RFC7252}} API.

Network management environments are, for a large part, built around the
RESTCONF paradigm {{RFC8040}}. RESTCONF exposes the same YANG data
models, but through an HTTP API, with data encoded in JSON or XML and
with nodes identified by their names. The tools of these environments
(controllers, orchestrators, scripts, browsers) therefore cannot
directly talk to a CORECONF device: they do not speak CoAP, they do not
manipulate SIDs and CBOR, they do not include SIDs in the URI, and they
do not know the compact datastore organization. Integrating constrained
devices in such an environment would require each tool to be extended.

This document describes how a CORECONF interface can interact with
HTTP, either with a web browser, through pages in HTML, or with a
RESTCONF client. A gateway receives the HTTP requests, converts them
into CORECONF requests, and converts the answers back, without any
change on the device side.

# Requirements Language

{::boilerplate bcp14-tagged}

# Terminology {#terminology}

# Gateway Architecture {#architecture}

The gateway is a simple proxy: it receives the HTTP requests (GET, PUT,
POST, DELETE, ...) and converts them into CORECONF requests, and it
converts the answers back.

This document studies the case where the device only implements the
FETCH and iPATCH methods {{RFC8132}}, and not GET. This has an impact:
a GET on the datastore resource ("GET /c") retrieves the whole
datastore ({{Section 3.3 of I-D.ietf-core-comi}}), while a FETCH
retrieves one or more instance-values, designated by the
instance-identifiers carried in its payload
({{Section 3.1.3 of I-D.ietf-core-comi}}): a FETCH contains at least one
SID, and there is no FETCH equivalent of "GET /c".

To do this conversion, the gateway needs the SID files with the SID
extensions {{I-D.toutain-core-sid-extension}}. These files can be
directly stored inside the gateway, or can be discovered using the DNS
{{I-D.toutain-core-sid-encoding}}.

The gateway serves several devices. The device addressed by a RESTCONF
request is given by the host name of the request: the name of the
device followed by the domain of the gateway. For instance, the device
"device.example.com" is reached through the gateway "gw.example.net"
with the host name "device.example.com.gw.example.net". A DNS wildcard
record for "*.gw.example.net" points all these names to the gateway,
which then reaches the device with CoAP at the address of
"device.example.com". Other ways are possible, for instance putting the
name of the device in the path of the URI, before the RESTCONF root.
They have no impact on the rest of this document.

## Path Formats and Examples {#example}

The gateway accepts two formats of path to designate the data: the
RESTCONF format, and a format in the XPath style. In both, the path is
made of YANG identifiers, and the gateway converts it into the same
CORECONF request, which uses the CBOR representation.

The examples use the module example-system, derived from ietf-system
{{RFC7317}} by adding the leaf firstname to the list user and to its
key. Since it is no longer ietf-system, the module has another name, and
its SIDs are assumed, starting from 61000. {{fig-tree-auth}} gives the
YANG tree diagram {{RFC8340}} of the part of the module used by the
examples, with the SID of each node at the left of the tree. The gateway
finds these SIDs, the keys of the lists, and the types of the keys in
the SID file with the SID extensions.

~~~~
  SID
61000  module: example-system
61001    +--rw system
61002       +--rw authentication {authentication}?
61003          +--rw user-authentication-order*   identityref
61004          +--rw user* [name firstname] {local-users}?
61005             +--rw name              string
61006             +--rw firstname         string
61007             +--rw password?         ianach:crypt-hash
61008             +--rw authorized-key* [name]
61009                +--rw name         string
61010                +--rw algorithm    string
61011                +--rw key-data     binary
~~~~
{: #fig-tree-auth title="YANG tree of the module example-system, with the SIDs"}

The examples designate the authorized key "admin" of the user whose
name is "the sponge" and whose first name is "bob". The path crosses two
lists: the list user has a key made of two leaves, name and firstname,
in this order, and the list authorized-key has the key name. The gateway
converts the path into an instance-identifier, made of the SID of the
target followed by the keys of the lists crossed by the path, from the
outermost to the innermost, and in the order of the key statement within
a list ({{Section 6.13.1 of RFC9254}}). The line breaks inside the paths
are only added for readability.

### RESTCONF Format {#path-restconf}

The RESTCONF requests designate the data with a URI path made of YANG
identifiers, the keys of a list entry following the "=" character,
separated by commas when the key has several leaves
({{Section 3.5.3 of RFC8040}}), and carry the data in JSON or XML.

A GET on the leaf algorithm is converted into a FETCH carrying its
instance-identifier.

~~~~
GET /restconf/data/example-system:system/authentication/
    user=the%20sponge,bob/authorized-key=admin/algorithm

FETCH /c
Content-Format: TBD2 (application/yang-identifiers+cbor-seq)

[61010, "the sponge", "bob", "admin"]  / algorithm (SID 61010) /

CBOR: 84 19 ee 52 6a 74 68 65 20 73 70 6f 6e 67 65 63 62 6f 62
      65 61 64 6d 69 6e
~~~~

In the RESTCONF format, the "fields" query parameter
({{Section 4.8.3 of RFC8040}}) can select several nodes of the target.
In the following example, it selects the leaves algorithm and key-data
of the same list entry. The gateway converts the request into a FETCH
carrying one instance-identifier for each selected leaf, the keys being
repeated in each of them. The FETCH response carries the two values, in
the order of the request, and the gateway returns them in a single
answer, the list entry with only the selected leaves.

~~~~
GET /restconf/data/example-system:system/authentication/
    user=the%20sponge,bob/authorized-key=admin
    ?fields=algorithm;key-data

FETCH /c
Content-Format: TBD2 (application/yang-identifiers+cbor-seq)

[61010, "the sponge", "bob", "admin"], / algorithm (SID 61010) /
[61011, "the sponge", "bob", "admin"]  / key-data (SID 61011) /

CBOR: 84 19 ee 52 6a 74 68 65 20 73 70 6f 6e 67 65 63 62 6f 62
      65 61 64 6d 69 6e
      84 19 ee 53 6a 74 68 65 20 73 70 6f 6e 67 65 63 62 6f 62
      65 61 64 6d 69 6e
~~~~

For a request that carries data, the JSON body is converted into CBOR.
The target, with the keys of the lists crossed by its path, is the key
of the map; the names inside the body are replaced by SIDs,
delta-encoded from the SID of their parent. In the following example,
the PUT replaces the authorized key "admin" of the user "the sponge",
"bob"; the value of key-data, encoded in base64 in JSON, becomes a CBOR
byte string.

~~~~
PUT /restconf/data/example-system:system/authentication/
    user=the%20sponge,bob/authorized-key=admin
{ "example-system:authorized-key": [ {
    "name": "admin",
    "algorithm": "ssh-ed25519",
    "key-data": "AAECAw==" } ] }

iPATCH /c
Content-Format: TBD3 (application/yang-instances+cbor-seq)

{
  [61008, "the sponge", "bob", "admin"] : {  / authorized-key /
    1 : "admin",                             / name (61009) /
    2 : "ssh-ed25519",                       / algorithm (61010) /
    3 : h'00010203'                          / key-data (61011) /
  }
}

CBOR: a1 84 19 ee 50 6a 74 68 65 20 73 70 6f 6e 67 65 63 62 6f
      62 65 61 64 6d 69 6e a3 01 65 61 64 6d 69 6e 02 6b 73 73
      68 2d 65 64 32 35 35 31 39 03 44 00 01 02 03
~~~~

A deletion is converted into the same map, with the CBOR value
undefined (simple value 23) for the entry.

~~~~
DELETE /restconf/data/example-system:system/authentication/
       user=the%20sponge,bob/authorized-key=admin

iPATCH /c
Content-Format: TBD3 (application/yang-instances+cbor-seq)

{
  [61008, "the sponge", "bob", "admin"] : undefined
}

CBOR: a1 84 19 ee 50 6a 74 68 65 20 73 70 6f 6e 67 65 63 62 6f
      62 65 61 64 6d 69 6e f7
~~~~

### XPath Format {#path-xpath}

In the XPath format, the request only has a URI path: the path of the
data follows the path of the datastore, "/c", and each list entry is
designated by a predicate for each leaf of its key, written
`[key='value']` as in the instance-identifiers of
{{Section 6.11 of RFC7951}} ({{pred-textual}}). The square brackets are
percent-encoded in the request {{RFC3986}}; they are shown decoded for
readability.

This format cannot be used by a RESTCONF client, but a simple HTTP
client can use it. It is easily distinguished from the RESTCONF format:
its path starts with "/c", and not with the root of the RESTCONF API
("/restconf"), so that there is no ambiguity for the gateway.

~~~~
GET /c/example-system:system/authentication/
    user[name='the sponge'][firstname='bob']/
    authorized-key[name='admin']/algorithm

FETCH /c
Content-Format: TBD2 (application/yang-identifiers+cbor-seq)

[61010, "the sponge", "bob", "admin"]  / algorithm (SID 61010) /

CBOR: 84 19 ee 52 6a 74 68 65 20 73 70 6f 6e 67 65 63 62 6f 62
      65 61 64 6d 69 6e
~~~~

### Notifications {#notifications}

The notifications use the module example-port of {{I-D.ietf-core-comi}},
whose notification example-port-fault (SID 60010) contains the leaves
port-name (SID 60011) and port-fault (SID 60012).

A RESTCONF client receives the notifications as Server-Sent Events, by
a GET on the location of a stream, as long as it stays connected
({{Section 6 of RFC8040}}). The location of a stream is chosen by the
server, and listed in the "ietf-restconf-monitoring" module. The gateway
lists one stream for each notification of the modules of the device,
whose location is "/s/" followed by the path of the notification in the
XPath style, for instance "/s/example-port:example-port-fault". It
converts this path into the SID of the notification, and observes the
event stream of the device with a FETCH {{RFC7641}}.

Each CORECONF notification is sent as specified in
{{Section 6.4 of RFC8040}}: the data of the event is the notification in
JSON, the SIDs being replaced by the names, within the
"ietf-restconf:notification" container, and without the "event" field.
Since a CORECONF notification does not carry the time of the event, the
gateway sets the "eventTime" to the time at which it receives the
notification. When a CoAP notification carries several notifications,
ordered from the newest {{I-D.ietf-core-comi}}, the gateway sends them
from the oldest to the newest.

{{fig-notif-seq}} shows the exchanges between the device, the gateway,
and the RESTCONF client, with the content of each message next to its
arrow. TBD2 is the Content-Format application/yang-identifiers+cbor-seq,
and TBD3 the Content-Format application/yang-instances+cbor-seq
{{I-D.ietf-core-comi}}.

~~~~
 Device   Gateway  RESTCONF
                    client
   |        |        |
   |        |<-------|  GET /s/example-port:
   |        |        |      example-port-fault HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |  Accept: text/event-stream
   |        |        |
   |<-------|        |  FETCH /s
   |        |        |  Observe: 0
   |        |        |  Content-Format: TBD2
   |        |        |  60010                / example-port-fault /
   |        |        |  CBOR: 19 ea 6a
   |        |        |
   |------->|        |  2.05 Content
   |        |        |  Observe: 12
   |        |        |  Content-Format: TBD3
   |        |        |  {60010 : {           / example-port-fault /
   |        |        |     1 : "0/4/21",       / port-name /
   |        |        |     2 : "Open pin 2"}}  / port-fault /
   |        |        |  CBOR: a1 19 ea 6a a2 01 66 30 2f 34 2f
   |        |        |        32 31 02 6a 4f 70 65 6e 20 70 69
   |        |        |        6e 20 32
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: text/event-stream
   |        |        |
   |        |        |  data: {"ietf-restconf:notification": {
   |        |        |  data:  "eventTime": "2026-11-26T10:00:00Z",
   |        |        |  data:  "example-port:example-port-fault": {
   |        |        |  data:   "port-name": "0/4/21",
   |        |        |  data:   "port-fault": "Open pin 2"}}}
   |        |        |
   |        |------->|  : waiting
   |        |        |
   |------->|        |  2.05 Content
   |        |        |  Observe: 13
   |        |        |  Content-Format: TBD3
   |        |        |  {60010 : {...}}      / example-port-fault /
   |        |        |
   |        |------->|  data: {"ietf-restconf:notification": {...}}
   |        |        |
~~~~
{: #fig-notif-seq title="Time sequence of a subscription to a notification"}

While no notification arrives, the gateway periodically sends a
Server-Sent Events comment (": waiting"), so that the client and the
intermediaries do not close the connection.

When the device does not answer the FETCH, the gateway does not start
the stream, and answers with an error, as specified in
{{Section 7 of RFC8040}}:

~~~~
HTTP/1.1 500 Internal Server Error
Content-Type: application/yang-data+json

{
  "ietf-restconf:errors" : {
    "error" : [
      {
        "error-type" : "application",
        "error-tag" : "operation-failed",
        "error-message" : "no answer from the device"
      }
    ]
  }
}
~~~~

# Bootstrap {#bootstrap}

Before it can convert a request, the gateway has to know which CORECONF
device is addressed ({{architecture}}), which YANG modules this device
implements, and which SID files describe them.

## Universal SIDs and Local Names {#sid-vs-names}

The identifiers of RESTCONF are local. A path in the URI, like a member
name of the JSON encoding {{RFC7951}}, designates a node by the name of
its module followed by the name of the node. A module name is only
guaranteed to be unique within a server ({{Section 5.1 of RFC7950}}):
the developers of modules are only recommended to choose names with a
low probability of collision, and nothing prevents two organizations,
in particular in an industrial context, from using the same name. For
IETF YANG data models, the prefix "ietf-" in a module name can point to
an official YANG data model, but this is not always the case: only the
modules published by the IETF are registered in the IANA "YANG Module
Names" registry. A name therefore only takes its meaning once the
server is known.

On the contrary, a SID is universal: it belongs to a range allocated to
a single organization {{RFC9595}}, it never changes its meaning once
published, and it can easily lead to the YANG data model or to the SID
file, for instance through the DNS {{I-D.toutain-core-sid-encoding}} or
any kind of repository.

The gateway therefore cannot convert a RESTCONF identifier from its
name alone: the SID file necessary to the conversion cannot be found
from the RESTCONF identifier without a risk of ambiguity.

The gateway needs to query the device to get the SIDs of the modules in
use, and recovers the SID files from them: the numbers of these SIDs
carry the truth on the modules of the device. Each module is identified
by its entry-point SID, that is the SID assigned to the module itself,
which gives its SID file and its YANG module.
A RESTCONF identifier is then resolved among the modules of the
addressed device: the module name gives the entry-point SID, and the SID
file of the module gives the SIDs of the nodes. This is not ambiguous,
since the module names are unique within the device.

Two YANG modules can give the modules of a device with their SIDs: the
constrained YANG library ({{constrained-yang-library}}), whose proposal
has expired, and "ietf-coreconf-well-known", defined by this document
({{device-discovery}}).

## Constrained YANG Library {#constrained-yang-library}

{{I-D.ietf-core-yang-library}} defines a constrained version of the
YANG library {{RFC8525}}, the module "ietf-constrained-yang-library", in
which each module is identified by its SID, with an optional revision.
In addition to the modules, the library gives their features and
deviations, and the datastores. The gateway can read it with a FETCH to
learn the modules of the device.

This proposal has expired, and no SID has been allocated to the library.
{{I-D.ietf-core-comi}} assumes the SID 2351 for the container
yang-library. This document assumes that the SIDs of the module start
at 2350, its entry point, and are assigned as in a SID file generated
from the module, so that the container yang-library gets 2351.
{{fig-tree-yl}} gives the YANG tree diagram {{RFC8340}} of the library,
with the SID of each node at the left of the tree.

~~~~
  SID
 2350  module: ietf-constrained-yang-library
 2351    +--ro yang-library
 2358       +--ro module-set* [index]
 2368       |  +--ro index                 uint8
 2369       |  +--ro module* [identifier]
 2372       |  |  +--ro identifier    sid:sid
 2375       |  |  +--ro revision?     revision-identifier
 2374       |  |  +--ro namespace?    inet:uri
 2373       |  |  +--ro location*     inet:uri
 2376       |  |  +--ro submodule* [identifier]
 2377       |  |  |  +--ro identifier    sid:sid
 2379       |  |  |  +--ro revision?     revision-identifier
 2378       |  |  |  +--ro location*     inet:uri
 2371       |  |  +--ro feature*      sid:sid
 2370       |  |  +--ro deviation*    -> ../../module/identifier
 2359       |  +--ro import-only-module* [identifier revision]
 2360       |     +--ro identifier    sid:sid
 2363       |     +--ro revision      union
 2362       |     +--ro namespace?    inet:uri
 2361       |     +--ro location*     inet:uri
 2364       |     +--ro submodule* [identifier]
 2365       |        +--ro identifier    sid:sid
 2367       |        +--ro revision?     revision-identifier
 2366       |        +--ro location*     inet:uri
 2380       +--ro schema* [index]
 2381       |  +--ro index         uint8
 2382       |  +--ro module-set*   -> ../../module-set/index
 2355       +--ro datastore* [identifier]
 2356       |  +--ro identifier    ds:datastore-ref
 2357       |  +--ro schema        -> ../../schema/index
 2354       +--ro checksum      binary

         notifications:
 2352      +---n yang-library-update
 2353         +--ro checksum    -> /yang-library/checksum
~~~~
{: #fig-tree-yl title="YANG tree of the constrained YANG library, with the assumed SIDs"}

Moreover, the library carries more than the gateway needs to convert a
request. It keeps the structure of the YANG library {{RFC8525}} of the
Network Management Datastore Architecture (NMDA) {{RFC8342}}, in which
each datastore may have its own schema, made of module sets. A device
with the unified datastore of {{I-D.ietf-core-comi}} has a single
datastore, a single schema, and a single module set, but still carries
this structure. The library also lists the import-only modules, the
submodules, the features, and the deviations, and gives a checksum,
which changes with its content, so that a client can check its cache
without reading the whole library. To convert a request, the gateway
only needs the entry-point SIDs of the modules, and possibly their
revisions. The answer is therefore larger than the list of modules
alone: for the device of the examples, the answer of the library is 66
bytes, against 35 bytes for the list of modules ({{device-discovery}}).
The library also makes the implementation in the device more complex,
since the device has to build this structure and to maintain its
checksum.

## Well-Known List of Modules {#device-discovery}

The YANG module "ietf-coreconf-well-known" ({{well-known-module}}),
defined by this document, is an attempt to have a minimal directory
indicating the modules present on the device.

"ietf-coreconf-well-known" is inspired by the constrained YANG library,
of which it only keeps the list of modules. Its list "module" gives the
YANG modules implemented by the device, each identified by its
entry-point SID {{RFC9595}}. The SID of this list is well-known (TBD4):
it is the SID that the gateway requests, with a FETCH on the datastore
resource of the device, to get the modules. The gateway thus determines
what the device does without any prior knowledge of it. When a request
arrives for a device that it does not know yet, the gateway first
requests this list, whatever the request, and keeps it for the next
requests. The datastore resource is configured in the gateway, and is
"/c" by default.

The list does not need to contain "ietf-coreconf-well-known" itself: a
device that answers the FETCH of TBD4 implements it. A device that does
not implement it returns the CBOR undefined value for TBD4, as for any
data node that it does not support
({{Section 3.1.3 of I-D.ietf-core-comi}}).

{{fig-tree-wk}} gives the YANG tree diagram {{RFC8340}} of the module,
with the SID of each node at the left of the tree. The SIDs are
assigned as in a SID file generated from the module: the entry point of
the module comes just before TBD4, and the leaves "entry-point",
"feature", and "revision" just after.

~~~~
   SID
TBD4-1  module: ietf-coreconf-well-known
TBD4      +--ro module* [entry-point]
TBD4+1       +--ro entry-point    sid:sid
TBD4+2       +--ro feature*       sid:sid
TBD4+3       +--ro revision?      revision-identifier
~~~~
{: #fig-tree-wk title="YANG tree of the module ietf-coreconf-well-known, with the SIDs"}

Each entry may also give the revision of the module, so that the
gateway selects the matching SID file. The revision is optional, since
it makes the list larger: when it is absent, the gateway uses the latest
SID file of the module, which is valid for the previous revisions, a SID
never changing its meaning. To stay compact, the revision has the type
of the constrained YANG library: a binary string of 4 bytes, each nibble
representing a digit of the revision date, encoded in 5 bytes in CBOR.
For instance, the revision 2014-08-06 is encoded as h'20140806'.

Each entry also lists the features of the module that the device
supports, each identified by its SID {{RFC9595}}. When no feature is
listed, the device supports none of the features of the module. The
gateway cannot learn them otherwise: a FETCH of a data node depending on
a feature returns the CBOR undefined value both when the feature is not
supported and when the node is not instantiated
({{Section 3.1.3 of I-D.ietf-core-comi}}).

The following example uses a device that implements, in addition to
"ietf-coreconf-well-known", the module ietf-system, whose SIDs are
assigned from 1700, and the module coreconf-m2m
{{I-D.toutain-t2trg-coreconf-m2m}}, whose SIDs are assigned from 62000.
The device gives the revision 2014-08-06 of ietf-system, and no
revision for coreconf-m2m. It supports the feature ntp of ietf-system,
whose SID is assumed to be 1710; coreconf-m2m has no feature.

~~~~
FETCH /c
Content-Format: TBD2 (application/yang-identifiers+cbor-seq)

TBD4                     / module (well-known SID) /

2.05 Content
Content-Format: TBD3 (application/yang-instances+cbor-seq)

{
  TBD4 : [                 / module (well-known SID) /
    {
      1 : 1700,            / entry-point (TBD4+1): ietf-system /
      2 : [1710],          / feature (TBD4+2): ntp /
      3 : h'20140806'      / revision (TBD4+3): 2014-08-06 /
    },
    {
      1 : 62000            / entry-point (TBD4+1): coreconf-m2m /
    }
  ]
}
~~~~

When the gateway needs the deviations of the modules, it can read the
YANG library {{I-D.ietf-core-yang-library}} of the device with CORECONF,
once the SID file of the YANG library is known.

# Resource Discovery {#resource-discovery}

The resource discovery with "/.well-known/core" does not concern
RESTCONF: it targets a CoAP client, or a simple HTTP client through the
gateway ({{gateway-well-known}}). A RESTCONF client uses another format:
it finds the root of the API with "/.well-known/host-meta"
({{Section 3.1 of RFC8040}}), and the modules with "ietf-yang-library"
{{RFC8525}}.

The "/.well-known/core" resource uses the CoRE Link Format {{RFC6690}}.
The URI of a resource is written between "<" and ">", and attributes may
be added to it, separated by ";", the links being separated by ",". Some
of these attributes are:

* "rt", the resource type, which tells what the resource is
  {{RFC6690}};

* "if", the interface description, which tells how to interact with the
  resource {{RFC6690}};

* "ct", the Content-Format of the representations of the resource
  {{RFC7252}};

* "sz", an estimate of the maximum size of the resource {{RFC6690}};

* "obs", which indicates that the resource can be observed {{RFC7641}};

* "ds", the SID of the datastore, defined by {{I-D.ietf-core-comi}}.

For instance, the following link designates the resource "/c", of type
"core.c.ds", which gives access to the unified datastore:

~~~~
</c>;rt="core.c.ds";ds=1029
~~~~

## Discovery in CORECONF {#comi-discovery}

{{I-D.ietf-core-comi}} defines two discovery mechanisms, the YANG
library {{I-D.ietf-core-yang-library}} and the resource discovery of the
CoRE Link Format {{RFC6690}}. An implementation may support one of them,
or both. Whatever the choice, a CORECONF endpoint supports at least one
discoverable datastore resource, of resource type "core.c.ds".

The resource discovery is optional. It is intended for the clients that
want to discover the available resources without the YANG library. A
client sends a GET on "/.well-known/core", with the resource type it is
looking for in the "rt" query parameter. The answer is a list of links
in the CoRE Link Format. Four resource types are defined, one for each
of the following subsections. The paths "/c" and "/s" of the examples
are not fixed: the implementer selects them, and the client learns them
through this discovery.

### Datastore Resource (core.c.ds) {#rt-ds}

~~~~
GET /.well-known/core?rt=core.c.ds

2.05 Content
Content-Format: 40 (application/link-format)

</c>;rt="core.c.ds";ds=1029
~~~~
{: #fig-rt-ds title="Discovery of the datastore resource"}

The returned information only tells that the datastore resource "/c" is
available. The value 1029 of the "ds" attribute refers to the unified
datastore, i.e., a datastore containing all the objects of the device,
both configuration and operational data.

A GET on "/c" returns the full datastore, with the data of all the
modules of the device. With the device of {{device-discovery}}, it
returns the list of modules (TBD4) and the data of coreconf-m2m and
ietf-system.

~~~~
GET /c

2.05 Content
Content-Format: 140 (application/yang-data+cbor; id=sid)

{
  TBD4 : [                / module (well-known SID) /
    { 1 : 1700,           / entry-point: ietf-system /
      2 : [1710],         / feature: ntp /
      3 : h'20140806' },  / revision /
    { 1 : 62000 }         / entry-point: coreconf-m2m /
  ],
  62002 : { ... },        / bootstrap /
  62011 : { ... },        / characteristics /
  62056 : { ... },        / transducers /
  ...                     / data nodes of ietf-system /
}
~~~~
{: #fig-ds-get title="Reading the full datastore"}

If we want to avoid implementing GET in the device, the client uses a
FETCH instead, and does not learn anything from the "core.c.ds" resource
type: a FETCH lists the SIDs requested, and this discovery does not give
any of them. The best strategy is then to FETCH the well-known SID of
the list of modules (TBD4) of "ietf-coreconf-well-known"
({{device-discovery}}), to learn which modules exist on the device, and
to find their top-level containers in the .sid and .yang files
retrieved.

### YANG Library (core.c.yl) {#rt-yl}

The resource type "core.c.yl" relies on the constrained YANG library
({{constrained-yang-library}}), which lists the modules present in the
device. This proposal has expired, and no SID has been allocated to the
library: the resource type refers to a module that is not standardized.
Its SID is assumed to be 2351, written "kv" in the base64 notation.

~~~~
GET /.well-known/core?rt=core.c.yl

2.05 Content
Content-Format: 40 (application/link-format)

</c/kv>;rt="core.c.yl"
~~~~
{: #fig-rt-yl title="Discovery of the YANG library"}

The response gives the root resource of the YANG library of the device.
Its path is the datastore path followed by the SID of the library. The
client then reads the library with CORECONF.

From the modules, their features, and their deviations, a client can
infer the data nodes that the device supports.

### Data Node Resources (core.c.dn) {#rt-dn}

A client discovers the data nodes of the device with a GET on
"/.well-known/core" with the resource type "core.c.dn". The device
answers with one link for each data node that it implements, that is
for everything that a client can request. The target of a link is the
datastore path followed by the SID of the node, written with the
characters of the base64url alphabet {{RFC4648}}, each character giving
6 bits of the SID, the most significant first.

~~~~
GET /.well-known/core?rt=core.c.dn

2.05 Content
Content-Format: 40 (application/link-format)

</c/a6>;rt="core.c.dn",
</c/a7>;rt="core.c.dn",
...
</c/PI7>;rt="core.c.dn",
...
~~~~
{: #fig-rt-dn title="Discovery of the data nodes"}

In {{fig-rt-dn}}, "a6" and "a7" stand for the SIDs 1722
(boot-datetime) and 1723 (current-datetime) of the module ietf-system,
and "PI7" for the SID 62011 (characteristics) of the module
coreconf-m2m. This writing is compact but not readable: the client has
to decode the SID, and then to look for its name in the SID file. A
client can then check that a data node is present, without reading the
YANG library.

The answer contains every data node of every module. For the device of
the examples, made of "ietf-coreconf-well-known", coreconf-m2m, and
ietf-system, it has 128 links: 3 for "ietf-coreconf-well-known", 68 for
coreconf-m2m, and 57 for ietf-system when all its features are
implemented. The answer is large, and brings little: a link gives
neither the name of the node, nor its module, nor the keys to use to
access it.

A link designates a data node, and not one of its instances: it gives
no idea of the keys to use to access the node. When the node is in a
list, the client has to find the keys of the list, and their types, in
the SID file with the SID extensions {{I-D.toutain-core-sid-extension}},
or in the YANG module. Neither does the link give the module of the
node, which has to be deduced from the SID. The list of links may become
very long; an implementation should then offer a way to obtain it with
several GET requests, for instance with pagination. How a SID is written
in a path segment is still an open issue of {{I-D.ietf-core-comi}}.

### Event Stream Resource (core.c.es) {#rt-es}

The YANG notifications of the device are delivered through event stream
resources, which the client observes {{RFC7641}}. A server has a default
stream, and may add others for different needs. As for the datastore,
the path of a stream is left to the implementer: "/s" is only an example
({{Section 3 of I-D.ietf-core-comi}}). The discovery with the resource
type "core.c.es" is therefore useful, since it gives the actual paths of
the streams.

~~~~
GET /.well-known/core?rt=core.c.es

2.05 Content
Content-Format: 40 (application/link-format)

</s>;rt="core.c.es"
~~~~
{: #fig-rt-es title="Discovery of the event stream"}

The response gives the location of the default stream, "/s" in the
example.

The client subscribes with a GET or a FETCH carrying the Observe option
{{RFC7641}} on the stream, the use of the Observe option with a FETCH
being specified in {{Section 2.4 of RFC8132}}. Each response contains a
CBOR sequence of zero or more notifications. With a GET, the client
receives all the notifications. With a FETCH, whose payload lists their
identifiers, it receives only some of them; a server that does not
support filtering ignores this list and sends all the notifications.

None of these four resource types lists the YANG modules of the device,
which are only given by the YANG library.

# Scenarios for a Simple HTTP Client {#scen-http}

In these scenarios, a client outside of the constrained network uses
HTTP and wants textual data, but remains in the CORECONF world. It
understands the CoRE Link Format, and follows the same steps as a
CORECONF client, with the same resources: the gateway only replaces CBOR
by JSON, and the SIDs by the names. The data are designated with the
XPath format ({{path-xpath}}).

In all the scenarios, of this section and of {{scen-restconf}}, the
device implements "ietf-coreconf-well-known" ({{well-known-module}}),
and the modules coreconf-m2m {{I-D.toutain-t2trg-coreconf-m2m}} and
ietf-system {{RFC7317}}. The interaction with the device is limited to
FETCH and iPATCH. In the figures, the HTTP messages start at the margin,
and the CoAP messages, exchanged with the device, are indented.

The number above an arrow between the device and the gateway is the size
in bytes of the CoAP message, with a token of 2 bytes, without UDP, IP,
and security headers. These sizes are estimates: the well-known SIDs are
assumed to be encoded on 3 bytes, and the data values are illustrative.

The scenarios read the whole datastore, read one leaf of a list entry,
write a leaf, and receive a notification. The list entry is the NTP
server "tic.nrc.ca" of ietf-system. The list ntp/server (SID 1756) has
the key name. The SIDs of ietf-system are those assigned in
{{I-D.ietf-core-comi}}: name is SID 1759, prefer is SID 1760, udp is SID
1761, and address is SID 1762. The values are illustrative.

## Reading the Datastore {#ds-textual}

The client first asks for the datastore resource (rt="core.c.ds"), and
then reads the whole datastore ({{fig-ds-text}}).

~~~~
 Device   Gateway    HTTP
                    client
   |        |        |
   |        |<-------|  GET /.well-known/core?rt=core.c.ds HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |
   |        |        |  [ Gateway only: unknown device, requests
   |        |        |    its list of modules ]
   |  14 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    Content-Format: TBD2
   |        |        |    TBD4          / list of modules /
   |  35 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Content-Format: TBD3
   |        |        |    {TBD4 : [{1 : 1700, 2 : [1710],
   |        |        |              3 : h'20140806'},
   |        |        |             {1 : 62000}]}
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/link-format
   |        |        |
   |        |        |  </c>;rt="core.c.ds";ds=1029
   |        |        |
   |        |<-------|  GET /c HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |  Accept: application/yang-data+json
   |        |        |
   |        |        |  [ Gateway only: since we want to avoid
   |        |        |    GET to the device, reads the .sid and
   |        |        |    .yang files of 1700 and 62000 to find
   |        |        |    their top-level data nodes ]
   |  26 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    Content-Format: TBD2
   |        |        |    62002,        / bootstrap /
   |        |        |    62011,        / characteristics /
   |        |        |    62056,        / transducers /
   |        |        |    ...           / ietf-system /
   | 172 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Content-Format: TBD3
   |        |        |    {62002 : {...}},
   |        |        |    {62011 : {...}},
   |        |        |    {62056 : {...}},
   |        |        |    ...
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/yang-data+json
   |        |        |
   |        |        |  {"ietf-coreconf-well-known:module": [...],
   |        |        |   "coreconf-m2m:bootstrap": {...},
   |        |        |   "coreconf-m2m:characteristics": {...},
   |        |        |   "coreconf-m2m:transducers": {...},
   |        |        |   ...}
   |        |        |
~~~~
{: #fig-ds-text title="Textual form of CORECONF, with ietf-coreconf-well-known"}

When the first request arrives, the device is unknown to the gateway.
Its first step is then to request the list of modules of the device,
with a FETCH of TBD4 ({{device-discovery}}), to be able to understand
the XPath of the requests ({{sid-vs-names}}). It keeps this list for
the next requests on the device, and answers the discovery, since it
knows the path of the datastore.

Since we want to avoid GET to the device ({{architecture}}), the GET
of the client on "/c" is then converted into a single FETCH, of
the data nodes that the SID files of the modules give at the top level.
A data node which the device does not support, or which has no value,
is returned as undefined {{I-D.ietf-core-comi}}, and the gateway omits
it.

A YANG module is not a data node: the entry-point SID of a module cannot
be requested with a FETCH to obtain all its data. The gateway has to
list each of the top-level data nodes of each module. It finds their
SIDs in the SID file, but it also needs the YANG module: the SID file
gives the remote procedure calls and the notifications in the same way
as the data nodes, and they cannot be requested. For instance, the
module coreconf-m2m has six top-level items: bootstrap (62002),
characteristics (62011), and transducers (62056) are data nodes, whereas
history (62040) and sensor-alert (62052) are notifications, and
reset-stats (62049) is a remote procedure call.

Between the two FETCH, the gateway reads files which do not come from
the device. Without them, there is no means to know the SIDs to request:
a client which only talks to the device can only read the datastore with
a GET. A FETCH without argument, proposed in {{comi-proposal}}, removes
this need.

## Reading a Leaf of a List Entry {#pred-textual}

The client first discovers the YANG data models of the device with the
resource type "core.c.dm" ({{rt-dm}}). From the entry-point SID of
ietf-system, it retrieves the YANG module, and finds the path of the
leaf that it wants, and the key of the list. It then reads this leaf,
the address of the NTP server "tic.nrc.ca", designated with the XPath
format ({{path-xpath}}): unlike the RESTCONF format, the predicates name
the keys. The square brackets are percent-encoded in the request
{{RFC3986}}; the figure shows them decoded for readability
({{fig-pred-text}}).

~~~~
 Device   Gateway    HTTP
                    client
   |        |        |
   |        |<-------|  GET /.well-known/core?rt=core.c.dm HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |
   |        |        |  [ Gateway only: unknown device, requests
   |        |        |    its list of modules ]
   |  14 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    Content-Format: TBD2
   |        |        |    TBD4          / list of modules /
   |  35 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Content-Format: TBD3
   |        |        |    {TBD4 : [{1 : 1700, 2 : [1710],
   |        |        |              3 : h'20140806'},
   |        |        |             {1 : 62000}]}
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/link-format
   |        |        |
   |        |        |  </c/ietf-coreconf-well-known:>;
   |        |        |    rt="core.c.dm";sid=TBD4-1,
   |        |        |  </c/ietf-system:>;rt="core.c.dm";
   |        |        |    sid=1700;ft="1710";rev=20140806,
   |        |        |  </c/coreconf-m2m:>;rt="core.c.dm";
   |        |        |    sid=62000
   |        |        |
   |        |        |  [ Client only: retrieves the YANG module
   |        |        |    of SID 1700, and finds the path of the
   |        |        |    leaf address and the key of the list
   |        |        |    server ]
   |        |        |
   |        |<-------|  GET /c/ietf-system:system/ntp/
   |        |        |    server[name='tic.nrc.ca']/udp/address
   |        |        |    HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |  Accept: application/yang-data+json
   |        |        |
   |        |        |  [ Gateway only: the modules are known
   |        |        |    since the discovery; finds 1762 and
   |        |        |    the type of the key in the SID file
   |        |        |    of 1700 ]
   |  26 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    Content-Format: TBD2
   |        |        |    [1762, "tic.nrc.ca"]  / address /
   |  28 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Content-Format: TBD3
   |        |        |    {1762 : "132.246.11.231"}  / address /
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/yang-data+json
   |        |        |
   |        |        |  {"ietf-system:address": "132.246.11.231"}
   |        |        |
~~~~
{: #fig-pred-text title="Reading a leaf of a list entry: simple HTTP gateway"}

The exchange starts from scratch: the device is unknown to the gateway
when the discovery arrives. The gateway first requests the list of
modules of the device ({{device-discovery}}), builds the "core.c.dm"
links from it, and keeps it for the next requests. When the request on
the leaf arrives, the list gives the entry-point SID of ietf-system
from its name. A single request is then sent on the constrained link:
the SID of the leaf and the value of the key of the list designate the
instance, and no other data node has to be listed. The SID file needs
the SID extensions {{I-D.toutain-core-sid-extension}}, which give the
keys of the list and their types.

## Writing a Leaf {#write-textual}

The client changes the leaf prefer of the NTP server "tic.nrc.ca" with a
PUT, the device being known ({{pred-textual}}). The gateway converts the
PUT into an iPATCH, which replaces the value of the leaf, or creates it
({{fig-write-text}}).

~~~~
 Device   Gateway    HTTP
                    client
   |        |        |
   |        |<-------|  PUT /c/ietf-system:system/ntp/
   |        |        |    server[name='tic.nrc.ca']/prefer
   |        |        |    HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |  Content-Type: application/yang-data+json
   |        |        |
   |        |        |  {"ietf-system:prefer": false}
   |        |        |
   |        |        |  [ Gateway only: finds 1760 and the type
   |        |        |    of the key in the SID file of 1700 ]
   |  28 B  |        |
   |<-------|        |    iPATCH /c
   |        |        |    Content-Format: TBD3
   |        |        |    {[1760, "tic.nrc.ca"] : false}
   |   6 B  |        |
   |------->|        |    2.04 Changed
   |        |        |
   |        |------->|  HTTP/1.1 204 No Content
   |        |        |
~~~~
{: #fig-write-text title="Writing a leaf: simple HTTP gateway"}

An iPATCH is answered with 2.04 (Changed), whether it replaces the value
or creates it ({{I-D.ietf-core-comi}}). The gateway cannot tell the two
cases apart, and answers 204 (No Content).

## Receiving a Notification {#notif-textual}

The client receives the notification sensor-alert of coreconf-m2m (SID
62052), sent when a measurement exceeds a threshold. It contains the
list target (SID 62053), whose entries give the type of the measurement
(SID 62054), an identity derived from transducer-type, and its value
(SID 62055). The type is the identity temperature of a module describing
the sensor, named example-sensor in this example, whose SID is assumed
to be 63001.

As in {{notifications}}, the client receives the notifications as
Server-Sent Events, by a GET on "/s/" followed by the path of the
notification in the XPath style. The gateway observes the event stream
of the device with a FETCH {{RFC7641}} on the SID of the notification.
Since the gateway only replaces CBOR by JSON, and the SIDs by the names,
each notification is sent as is, without the
"ietf-restconf:notification" container ({{fig-notif-text}}).

~~~~
 Device   Gateway    HTTP
                    client
   |        |        |
   |        |<-------|  GET /s/coreconf-m2m:sensor-alert HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |  Accept: text/event-stream
   |  15 B  |        |
   |<-------|        |    FETCH /s
   |        |        |    Observe: 0
   |        |        |    Content-Format: TBD2
   |        |        |    62052         / sensor-alert /
   |  10 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Observe: 12
   |        |        |    Content-Format: TBD3
   |        |        |    (empty payload)
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: text/event-stream
   |        |        |
   |  26 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Observe: 13
   |        |        |    Content-Format: TBD3
   |        |        |    {62052 : {1 : [        / target /
   |        |        |      {1 : 63001,          / temperature /
   |        |        |       2 : 31}]}}          / value /
   |        |        |
   |        |------->|  data: {"coreconf-m2m:sensor-alert": {
   |        |        |  data:  "target": [{
   |        |        |  data:   "type": "example-sensor:temperature",
   |        |        |  data:   "value": "31"}]}}
   |        |        |
~~~~
{: #fig-notif-text title="Receiving a notification: simple HTTP gateway"}

The first response, which establishes the subscription, carries no
notification, since the device has nothing to report yet
({{I-D.ietf-core-comi}}): the gateway only starts the stream. The
following responses carry the notifications. The value of the Observe
option is a sequence number chosen by the device {{RFC7641}}. The value
of the measurement is an int64, written as a string in JSON
({{Section 6.1 of RFC7951}}).

# Scenarios for a RESTCONF Client {#scen-restconf}

In these scenarios, we study how a RESTCONF gateway can interact with a
CORECONF device. The client is an ordinary RESTCONF client, which does
not know that the device uses CORECONF: it uses neither
"/.well-known/core" nor "/c". The search for the root of the API and
for "ietf-yang-library" precedes the access to the data; these steps
are the same in all the cases. The data are designated with the
RESTCONF format ({{path-restconf}}).

The device and the conventions of the figures are those of
{{scen-http}}. The CoAP messages are only summarized, since they are
detailed in {{scen-http}}. The scenarios read the whole datastore and
one entry of a list, the NTP server "tic.nrc.ca" of ietf-system.

## Reading the Datastore {#ds-restconf}

The client first searches for the root of the API and reads
"ietf-yang-library" ({{fig-ds-restconf-yl}}), and then reads the whole
datastore ({{fig-ds-restconf}}).

~~~~
 Device   Gateway  RESTCONF
                    client
   |        |        |
   |        |<-------|  GET /.well-known/host-meta HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |
   |<-------|        |    FETCH /c  TBD4  / list of modules /
   |------->|        |    2.05 Content  {TBD4 : [...]}
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/xrd+xml
   |        |        |
   |        |        |  <XRD ...>
   |        |        |    <Link rel='restconf' href='/restconf'/>
   |        |        |  </XRD>
   |        |        |
   |        |<-------|  GET /restconf/data/
   |        |        |    ietf-yang-library:yang-library HTTP/1.1
   |        |        |
   |        |        |  [ Gateway only: builds yang-library from
   |        |        |    the list of modules, the .sid and
   |        |        |    .yang files ]
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/yang-data+json
   |        |        |
   |        |        |  {"ietf-yang-library:yang-library": {...}}
   |        |        |
~~~~
{: #fig-ds-restconf-yl title="RESTCONF client: root of the API and YANG library"}

The gateway has more work to do than in {{ds-textual}}:

1. When the first request arrives, the device is unknown to the
   gateway: it requests the list of modules of the device, as in
   {{ds-textual}}, and keeps it for the next requests.

2. It answers the search for the root of the RESTCONF API
   ({{Section 3.1 of RFC8040}}).

3. It builds the module "ietf-yang-library" {{RFC8525}}, which the
   device does not implement, without any exchange with the device.

The list of modules gives the entry-point SID, the features, and the
revision of each module. The entry-point SID and the revision select
the SID file and the YANG module. The name of the module comes from the
SID file, and the namespace, the submodules, and the import-only modules
from the YANG module. When the list gives no revision, as for
coreconf-m2m, the gateway uses the revision of the latest SID file. The
features are converted from their SIDs into their names. The other
parameters take default values: a single module set and schema, used by
the running and operational datastores, and no deviation. When the
device also implements the constrained YANG library, the gateway takes
the deviations from it. The "content-id" is computed by the gateway, for
instance from the list of modules, so that it changes with it.

{{fig-ds-restconf-yl-json}} gives the answer of the gateway. The module
set lists the three modules of the device, including
"ietf-coreconf-well-known", and the modules that they import. The
revisions of the import-only modules are those of the YANG modules used
by the gateway, the import statements of the example not giving any
revision. Only the first of them are shown.

~~~~
{
  "ietf-yang-library:yang-library": {
    "module-set": [
      {
        "name": "device",
        "module": [
          {
            "name": "ietf-coreconf-well-known",
            "revision": "2026-12-04",
            "namespace":
              "urn:ietf:params:xml:ns:yang:ietf-coreconf-well-known"
          },
          {
            "name": "ietf-system",
            "revision": "2014-08-06",
            "namespace": "urn:ietf:params:xml:ns:yang:ietf-system",
            "feature": ["ntp"]
          },
          {
            "name": "coreconf-m2m",
            "revision": "2026-09-01",
            "namespace": "urn:ietf:params:xml:ns:yang:coreconf-m2m"
          }
        ],
        "import-only-module": [
          {
            "name": "ietf-sid-file",
            "revision": "2024-07-31",
            "namespace": "urn:ietf:params:xml:ns:yang:ietf-sid-file"
          },
          {
            "name": "ietf-yang-types",
            "revision": "2013-07-15",
            "namespace":
              "urn:ietf:params:xml:ns:yang:ietf-yang-types"
          },
          ...
        ]
      }
    ],
    "schema": [
      {
        "name": "device",
        "module-set": ["device"]
      }
    ],
    "datastore": [
      {
        "name": "ietf-datastores:running",
        "schema": "device"
      },
      {
        "name": "ietf-datastores:operational",
        "schema": "device"
      }
    ],
    "content-id": "1700-20140806-1710-62000"
  }
}
~~~~
{: #fig-ds-restconf-yl-json title="YANG library built by the gateway"}

The client then reads the whole datastore ({{fig-ds-restconf}}). The
gateway converts the request on "/restconf/data" into the same FETCH as
in {{ds-textual}}, of the top-level data nodes of the modules, and
returns the data in the "ietf-restconf:data" container.

~~~~
 Device   Gateway  RESTCONF
                    client
   |        |        |
   |        |<-------|  GET /restconf/data HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |
   |<-------|        |    FETCH /c  62002, 62011, 62056, ...
   |------->|        |    2.05 Content  {62002 : {...}}, ...
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/yang-data+json
   |        |        |
   |        |        |  {"ietf-restconf:data": {
   |        |        |    "coreconf-m2m:bootstrap": {...},
   |        |        |    "coreconf-m2m:characteristics": {...},
   |        |        |    "coreconf-m2m:transducers": {...},
   |        |        |    ...}}
   |        |        |
~~~~
{: #fig-ds-restconf title="RESTCONF client: reading the datastore"}

## Reading a List Entry {#pred-restconf}

The search for the root of the API and for "ietf-yang-library" is the
same as in {{fig-ds-restconf}}. Only the path of the request, and the
exchange with the device, depend on the data ({{fig-pred-restconf}}).

~~~~
 Device   Gateway  RESTCONF
                    client
   |        |        |
   |        |<-------|  GET /restconf/data/ietf-system:system/
   |        |        |    ntp/server=tic.nrc.ca HTTP/1.1
   |        |        |
   |<-------|        |    FETCH /c  [1756, "tic.nrc.ca"]
   |------->|        |    2.05 Content  {1756 : {...}}
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  {"ietf-system:server": [{...}]}
   |        |        |
~~~~
{: #fig-pred-restconf title="Reading a list entry: full RESTCONF client"}

# Proposals {#proposals}

This section gathers the proposals of this document: the evolutions of
{{I-D.ietf-core-comi}} on the device side ({{comi-proposal}}), and the
resources that the gateway builds on behalf of the device
({{gateway-well-known}}).

## Proposals for CORECONF {#comi-proposal}

This document proposes the following evolutions of the resource
discovery of {{I-D.ietf-core-comi}}:

* Remove the resource type "core.c.yl", since the constrained YANG
  library on which it relies has expired ({{rt-yl}}).

* Keep the resource types "core.c.ds" and "core.c.dn", even if they do
  not carry all the information needed for a client to access the
  information inside the modules ({{rt-ds}}, {{rt-dn}}).

* Keep the resource type "core.c.es", which gives the paths of the event
  streams, chosen by the implementer ({{rt-es}}).

* A FETCH on the datastore resource without argument, that is without
  any instance-identifier in its payload, should behave as a GET on the
  datastore resource, and return the whole datastore. A client that
  avoids GET to the device, such as the gateway, can then read the whole
  datastore without knowing the SIDs of the top-level data nodes
  ({{ds-textual}}).

* Write a new document defining the resource type "core.c.dm" (YANG
  data model), which can make the resource discovery more efficient
  ({{rt-dm}}).

### YANG Data Model Resources (core.c.dm) {#rt-dm}

The resource type "core.c.dm" gives one link for each YANG module
implemented by the device. The target of the link is the datastore path
followed by the name of the module and a colon, as in a path in the
XPath style, for instance "/c/coreconf-m2m:". The new attribute "sid"
gives its entry-point SID. The name is easy to read, but ambiguous
({{sid-vs-names}}); the entry-point SID is non-ambiguous. From it, the
client retrieves the YANG module and the SID file, and knows what it can
request: the data nodes of the module, their SIDs, and the keys of the
lists.

Two other new attributes give the information of the list of modules
of "ietf-coreconf-well-known" ({{device-discovery}}):

* "ft" lists the SIDs of the features of the module supported by the
  device, separated by spaces. When it is absent, the device supports
  none of the features of the module.

* "rev" gives the revision of the module, written with the eight digits
  of its date (YYYYMMDD). When it is absent, the client uses the latest
  revision of the module.

The ABNF {{RFC5234}} of these attributes, which extends the link
extensions of {{RFC6690}}, is:

~~~~
link-extension    = ( "sid" "=" sid )
                      ; entry-point SID of the module
                  / ( "ft" "=" DQUOTE sid *( SP sid ) DQUOTE )
                      ; SIDs of the supported features
                  / ( "rev" "=" revision )
                      ; revision of the module
sid               = 1*DIGIT
revision          = 8DIGIT
                      ; YYYYMMDD
~~~~

With the device of the examples, the links also include
"ietf-coreconf-well-known", whose entry-point SID is TBD4-1
({{device-discovery}}):

~~~~
GET /.well-known/core?rt=core.c.dm

2.05 Content
Content-Format: 40 (application/link-format)

</c/ietf-coreconf-well-known:>;rt="core.c.dm";sid=TBD4-1,
</c/ietf-system:>;rt="core.c.dm";sid=1700;ft="1710";rev=20140806,
</c/coreconf-m2m:>;rt="core.c.dm";sid=62000
~~~~
{: #fig-rt-dm title="Discovery of the YANG data models"}

The gateway can build the same links on behalf of the device
({{gateway-well-known}}).

The client can learn the XPath of the data nodes and the keys of the
lists from the YANG data model pointed out by the "sid" value.

## Proposals for the Gateway {#gateway-well-known}

The gateway can build, on behalf of the device, the "/.well-known/core"
resource defined in {{I-D.ietf-core-comi}}, from the list of modules
given by "ietf-coreconf-well-known". This resource targets a simple HTTP
client ({{resource-discovery}}), while the device itself only
implements the compact list of its modules. The gateway builds the
following links:

* The datastore resource (rt="core.c.ds"): the path is the one
  configured in the gateway, "/c" by default, and the "ds" attribute is
  1029, the SID of the unified datastore.

* The YANG data models (rt="core.c.dm", {{rt-dm}}): one link for each
  module of the list, with its features and its revision, and one for
  "ietf-coreconf-well-known" itself, with the entry-point SID TBD4-1.
  The list does not contain this module ({{device-discovery}}), but the
  device implements it, since it answered the FETCH of TBD4. The links
  are those of {{fig-rt-dm}}.

* The data node resources (rt="core.c.dn"): for each module of the
  list, the gateway takes the data nodes of its SID file, and builds the
  location of each of them from its SID, encoded as specified in
  {{I-D.ietf-core-comi}}.

* The event stream resource (rt="core.c.es"): the path is the one of
  the event stream of the device, configured in the gateway, "/s" by
  default.

In the following example, the device implements ietf-system (entry
point 1700), whose SID file gives the data nodes boot-datetime (SID
1722) and current-datetime (SID 1723), and coreconf-m2m (entry point
62000), whose SID file gives, among others, the data nodes bootstrap
(SID 62002), characteristics (SID 62011), and transducers (SID 62056).

~~~~
GET /.well-known/core?rt=core.c.ds

2.05 Content
Content-Format: 40 (application/link-format)

</c>;rt="core.c.ds";ds=1029

GET /.well-known/core?rt=core.c.dn

2.05 Content
Content-Format: 40 (application/link-format)

</c/a6>;rt="core.c.dn",
</c/a7>;rt="core.c.dn",
...
</c/PIy>;rt="core.c.dn",
...
</c/PI7>;rt="core.c.dn",
...
</c/PJo>;rt="core.c.dn",
...

GET /.well-known/core?rt=core.c.es

2.05 Content
Content-Format: 40 (application/link-format)

</s>;rt="core.c.es"
~~~~

# YANG Module for the Well-Known List of Modules {#well-known-module}

The tree diagram of the module is:

~~~~
module: ietf-coreconf-well-known
  +--ro module* [entry-point]
     +--ro entry-point    sid:sid
     +--ro feature*       sid:sid
     +--ro revision?      revision-identifier
~~~~

~~~~ yang
<CODE BEGINS> file "ietf-coreconf-well-known@2026-12-04.yang"
module ietf-coreconf-well-known {
  yang-version 1.1;
  namespace "urn:ietf:params:xml:ns:yang:ietf-coreconf-well-known";
  prefix cwk;

  import ietf-sid-file {
    prefix sid;
    reference "RFC 9595";
  }

  organization "Personal contribution";
  contact
    "Editor: Javier A. Fernandez
      <mailto:javier-alejandro.fernandez@imt-atlantique.fr>

             Laurent Toutain
             <mailto:laurent.toutain@imt-atlantique.fr>";
  description
    "List of the YANG modules implemented by a CORECONF device,
     each identified by its entry-point SID. The SID of this list
     is well-known, so that a client can retrieve it without any
     prior knowledge of the device.";

  revision 2026-12-04 {
    description
      "Initial revision.";
    reference "draft-toutain-core-restconf-coreconf-gateway";
  }

  typedef revision-identifier {
    type binary {
      length "4";
    }
    description
      "Revision date encoded as a binary string, each nibble
       representing a digit of the revision date. For example,
       revision 2018-09-21 is encoded as 0x20 0x18 0x09 0x21.";
    reference
      "draft-ietf-core-yang-library: Constrained YANG Module
       Library";
  }

  list module {
    key "entry-point";
    config false;
    description
      "YANG module implemented by the device.";
    leaf entry-point {
      type sid:sid;
      description
        "Entry-point SID of the module, that is the SID assigned
         to the module itself.";
    }
    leaf-list feature {
      type sid:sid;
      description
        "SID of a feature of the module supported by the device.
         When no feature is listed, the device supports none of
         the features of the module.";
    }
    leaf revision {
      type revision-identifier;
      description
        "Revision of the module implemented by the device. When
         absent, the client uses the latest SID file of the
         module.";
    }
  }
}
<CODE ENDS>
~~~~
{: #fig-well-known-yang title="YANG module listing the modules of a device"}

# Security Considerations {#security-considerations}

# IANA Considerations {#iana-considerations}

This document requests IANA to:

* register the resource type "core.c.dm" (YANG data model) in the
  "Resource Type (rt=) Link Target Attribute Values" registry
  {{RFC6690}};
* register the "sid", "ft", and "rev" attributes in the "Target
  Attributes" registry {{RFC9423}};
* register the namespace
  "urn:ietf:params:xml:ns:yang:ietf-coreconf-well-known" in the "IETF
  XML Registry";
* register the module "ietf-coreconf-well-known" in the "YANG Module
  Names" registry;
* allocate a SID range for this module in the "YANG SID" registry
  {{RFC9595}}, the SID of the list "module" being the well-known
  SID TBD4.

The Content-Formats TBD2 and TBD3 are those of
{{I-D.ietf-core-comi}}.

--- back

<!--
# Changes {#changes}

* Initial version.
* {{architecture}}: the device can also be designated otherwise than by
  the host name, for instance by its name in the path of the URI,
  without impact on the rest of the document. {{bootstrap}} refers to
  {{architecture}} for the addressed device.
* {{bootstrap}}: new section "Universal SIDs and Local Names"
  ({{sid-vs-names}}): the RESTCONF identifiers (module and node names
  in the path or in the JSON member names) are only meaningful within a
  server, while a SID is universal. The gateway therefore first queries
  the device to learn the SIDs that it implements, which then convert
  the RESTCONF identifiers. The paragraphs on the ambiguity of the
  module names, in {{bootstrap}} and in "SID File Retrieval", are merged
  into it. A SID leads to the YANG data model or to the SID file through
  the DNS or any kind of repository, while the SID file cannot be found
  from a RESTCONF identifier without a risk of ambiguity.
* {{bootstrap}}: new section "Constrained YANG Library"
  ({{constrained-yang-library}}), presenting the expired proposal
  {{I-D.ietf-core-yang-library}} before "ietf-coreconf-well-known",
  whose section is renamed "Well-Known List of Modules"
  ({{device-discovery}}). {{rt-yl}} refers to it.
* {{constrained-yang-library}}: added the YANG tree of the constrained
  YANG library with the SIDs assumed by this document, from 2350 (entry
  point), the container yang-library getting 2351 as assumed by
  {{I-D.ietf-core-comi}}. The deltas of the first exchange with the
  library are those of these
  SIDs, and no longer illustrative.
* {{constrained-yang-library}}: explains why the library carries more
  than the gateway needs (NMDA structure {{RFC8342}} with datastores,
  schemas, and module sets, import-only modules, submodules, features,
  deviations, and checksum for the cache of the clients), and that it
  makes the implementation in the device more complex.
* {{device-discovery}}: "ietf-coreconf-well-known" is presented first as
  an attempt to have a minimal directory indicating the modules present
  on the device. Added its YANG tree with the SIDs: TBD4 is the SID of
  the list "module", requested by the gateway to get the modules, the
  entry point of the module being TBD4-1 and the leaves TBD4+1 and
  TBD4+2.
* {{device-discovery}}, {{gateway-well-known}}: the paragraph on the
  difficulty of putting "/.well-known/core" on a constrained device is
  moved to the construction of "/.well-known/core" by the gateway. It
  now states that none of the resource types lists the YANG modules,
  instead of saying that they are identified by their names.
* {{device-discovery}}, {{well-known-module}}: the revision of a module
  has a single type, aligned on the constrained YANG library: a binary
  string of 4 bytes, each nibble representing a digit of the revision
  date (e.g., h'20140806'). The union of an integer and of a string is
  removed. The module revision is 2026-12-04.
* {{device-discovery}}: the list does not need to contain
  "ietf-coreconf-well-known" itself, since a device that answers the
  FETCH of TBD4 implements it, and a device that does not implement it
  returns the CBOR undefined value.
* {{bootstrap}}: the section "SID File Retrieval" is removed, the
  document not focusing on the way the SID files are found; the
  architecture ({{architecture}}) only states that they are stored in
  the gateway or discovered with the DNS. The section {{bootstrap}} is
  renamed "Bootstrap".
* {{gateway-well-known}}: the "/.well-known/core" built by the gateway
  targets a simple HTTP client, such as one using the XPath format; a
  RESTCONF client uses another format, "/.well-known/host-meta" and
  "ietf-yang-library", built from the same list of modules.
* {{resource-discovery}}: the section states at its beginning that the
  resource discovery with "/.well-known/core" does not concern RESTCONF,
  whose clients use "/.well-known/host-meta" and "ietf-yang-library".
* {{rt-ds}}: the paragraph on the FETCH starts from the wish to avoid
  implementing GET in the device, and the client finds the top-level
  containers of the modules in the .sid and .yang files retrieved.
* {{rt-yl}}: insists on the fact that the constrained YANG library, on
  which the resource type "core.c.yl" relies, has expired, and that no
  SID has been allocated to it.
* {{rt-dn}}: explains that the device answers with one link for each
  data node that can be requested, whose target is the SID written in
  base64url {{RFC4648}}, which is not readable, and that the link gives
  no idea of the keys to use to access the node. The explanation is
  given at the beginning of the section, before the exchange. The
  answer for the device of the examples has 128 links: it is large and
  brings little.
* {{comi-proposal}}: new section proposing changes to the resource
  discovery of {{I-D.ietf-core-comi}}: remove "core.c.yl", since the
  constrained YANG library has expired, keep "core.c.ds" and
  "core.c.dn", and write a new document defining "core.c.dm", with one
  link per YANG module and the "sid" attribute giving its entry-point
  SID, to make the resource discovery more efficient. The new resource
  type is only listed in the proposal, and explained in its own section
  ({{rt-dm}}). The target of a "core.c.dm" link is the module name
  followed by a colon (e.g., "/c/coreconf-m2m:"), on the device as on
  the gateway. The links include "ietf-coreconf-well-known", with its
  entry-point SID TBD4-1; the gateway adds it, although the list of
  modules does not contain it. The client learns the XPath of the data
  nodes and the keys of the lists from the YANG data model pointed out
  by the "sid" value.
* {{scen-http}}: the scenarios are organized by gateway: a simple HTTP
  gateway ({{scen-http}}) and a RESTCONF gateway ({{scen-restconf}}),
  each reading the datastore and a list entry. The constrained YANG
  library and the costs on the constrained link are common to both.
* {{scen-http}}, {{device-discovery}}: when a request arrives for a
  device unknown to the gateway, the first step of the gateway is to
  request the list of modules (TBD4), to understand the XPath of the
  requests, whatever the request. In the figures, this FETCH moves to
  the first request of the client ("/.well-known/core" or
  "/.well-known/host-meta"), and the GET on the data is converted into a
  single FETCH, since we want to avoid GET to the device.
* {{comi-proposal}}: a FETCH on "/c" without argument should behave as
  a GET on "/c", and return the whole datastore.
* {{pred-textual}}: more complete exchange with the simple HTTP gateway:
  the client discovers the YANG data models with "core.c.dm", retrieves
  the YANG module of ietf-system, and reads the leaf address of the NTP
  server "tic.nrc.ca". The exchange starts from scratch: the gateway
  requests the list of modules of the device when the discovery
  arrives.
* {{write-textual}}, {{notif-textual}}: new examples with the simple
  HTTP gateway: a PUT on a leaf, converted into an iPATCH, and the
  notification sensor-alert of coreconf-m2m, received as Server-Sent
  Events without the "ietf-restconf:notification" container.
  The first response of the device, which establishes the
  subscription, is empty; the notification comes in a following
  response.
* {{ds-restconf}}: details how the gateway builds "ietf-yang-library"
  from "ietf-coreconf-well-known": the revision selects the SID file and
  the YANG module, which give the name, the namespace, the submodules,
  and the import-only modules; the other parameters take default
  values (single module set and schema, all the features, no
  deviation).
* {{device-discovery}}, {{well-known-module}}: each entry of the list
  of modules has an optional leaf-list "feature" giving the SIDs of the
  features supported by the device, since the gateway cannot learn them
  otherwise: a FETCH returns the CBOR undefined value both for an
  unsupported and for a non-instantiated node. The leaf "revision"
  becomes TBD4+3. The examples list the feature ntp of ietf-system, and
  the sizes and costs are updated. {{ds-restconf}}: the features of
  "ietf-yang-library" come from this list.
* {{ds-restconf}}: the figure is split in two: the search for the root
  of the API and the YANG library ({{fig-ds-restconf-yl}}), then the
  reading of the datastore ({{fig-ds-restconf}}). The YANG library
  built by the gateway is detailed ({{fig-ds-restconf-yl-json}}), with
  the origin of each of its parameters.
* {{gateway-well-known}}, {{iana-considerations}}: the resource type
  "core.c.ym" is renamed "core.c.dm", and the attribute "ep" is renamed
  "sid". The gateway no longer builds the "core.c.yl" link.
* {{rt-es}}: added an introduction on the event streams, whose paths are
  chosen by the implementer, which makes the discovery with "core.c.es"
  useful. {{comi-proposal}} keeps "core.c.es". The subscription uses a
  GET or a FETCH with the Observe option, the latter being specified in
  {{Section 2.4 of RFC8132}}.
* {{example}}: the path formats and the examples are in a single
  section, "Path Formats and Examples": the RESTCONF format
  ({{path-restconf}}) gives the GET, the "fields", the PUT, and the
  DELETE examples, then the XPath format ({{path-xpath}}), and the
  notifications. The SIDs of ietf-system used by the scenario of
  {{pred-textual}} are given in that scenario.
* {{example}}: the examples "URI with a predicate" and "Node below a
  list entry" on the NTP servers of ietf-system were removed, since
  {{example}} covers them; the PUT and DELETE examples now use the
  authorized key of the module example-system, with the composite key of
  the list user.
* {{example}}: the "Simple URI" example was removed.
* {{path-xpath}}: the XPath format cannot be used by a RESTCONF client,
  but a simple HTTP client can use it, and the gateway distinguishes it
  from the RESTCONF format by the start of the path ("/c" or
  "/restconf"), without ambiguity.
* {{path-restconf}}: second example, with the "fields" query parameter
  selecting two leaves of the list entry, converted into a FETCH with
  two instance-identifiers.
* {{example}}: the column of the SIDs in {{fig-tree-auth}} has the
  heading "SID".
* {{example}}: the module of the example, ietf-system with firstname
  added to the list user and to its key, is renamed example-system,
  since it is no longer ietf-system; its SIDs are assumed from 61000,
  and are given at the left of the YANG tree ({{fig-tree-auth}}).
* {{example}}: the SID of each node is given at the right of the
  YANG tree of the example ({{fig-tree-auth}}).
* {{example}}: the YANG tree diagram of the part of ietf-system used
  by the example, with firstname added to the list user and to its key,
  is given at the head of the example ({{fig-tree-auth}}).
* {{example}}: the "fields" query parameter is removed from the
  example, which designates the single leaf algorithm, converted into a
  FETCH with one instance-identifier; the XPath format only has a URI
  path, without query string.
* {{example}}: the example uses a list user whose key has two leaves,
  name ("the sponge") and firstname ("bob"), the module being modified
  as in {{Section 6.13.1 of RFC9254}}; the keys are separated by a comma
  in the RESTCONF format, and given by one predicate per leaf in the
  XPath format.
* {{example}}: new section with two subsections, the RESTCONF
  format ({{path-restconf}}) and the XPath format ({{path-xpath}}), both
  giving the example of the nested lists with the "fields" query
  parameter, converted into the same FETCH; the paragraph on the
  RESTCONF path was moved from {{architecture}} to {{path-restconf}}.
* {{architecture}}: added an example of a URI crossing two nested lists
  (user and authorized-key of ietf-system) with the "fields" query
  parameter, converted into a FETCH with two instance-identifiers, each
  made of a SID followed by the keys of the crossed lists.
* {{architecture}}: the gateway converts HTTP requests in general (GET,
  PUT, POST, DELETE, ...), and the document studies the case where the
  device only implements FETCH and iPATCH, without GET; since a FETCH
  contains at least one SID, there is no equivalent of "GET /c", which
  retrieves the whole datastore.
* {{introduction}}: the last paragraph states that the document
  describes how a CORECONF interface interacts with HTTP, either with a
  web browser, through pages in HTML, or with a RESTCONF client.
* {{architecture}}, {{bootstrap}}, {{pred-textual}}: a RESTCONF path
  gives the keys after "=", while the textual form of CORECONF uses
  predicates.
* {{scen-http}}: one subsection for each case; new case reading a list
  entry designated by a predicate ({{pred-textual}}).
* {{scen-http}}: the two scenarios are in a first-level section, with
  the two hypotheses on the device, followed by a section for the
  proposed simplifications; the figures
  show that the gateway reads the SID and YANG files to find the
  top-level data nodes to request.
* "Fetching a Whole Module": new, a FETCH of the entry-point SID of a
  module returns all its data.
* "SID File Retrieval": the gateway also needs the YANG modules, for
  their XML namespace; the YANG module and the SID file are linked to
  the entry-point SID of the module, since a module name is not
  guaranteed to be unique.
* {{device-discovery}}, {{resource-discovery}}: the examples use a
  device implementing ietf-system and coreconf-m2m, instead of the
  module example-port.
* {{resource-discovery}}: new subsection {{comi-discovery}} summarizing
  the discovery defined in {{I-D.ietf-core-comi}}, with one figure and
  one explanation for each resource type ({{rt-ds}}, {{rt-yl}},
  {{rt-dn}}, {{rt-es}}), before what the gateway builds
  ({{gateway-well-known}}).
* {{acknowledgments}}: added, with the role of Claude in the writing of
  this document.
* {{device-discovery}}: the device no longer needs "/.well-known/core",
  which is not compact and identifies the modules by their names. The
  new module "ietf-coreconf-well-known" ({{well-known-module}}) lists
  the entry-point SIDs of the modules implemented by the device, at a
  well-known SID (TBD4) that the gateway retrieves with a FETCH. The
  YANG library is only read when the features or deviations are
  needed.
* {{notifications}}: the content of each message is written next to its
  arrow in the time sequence diagram, which replaces the figure
  detailing the messages.
* {{notifications}}: the example is shown as a time sequence diagram
  between the device, on the left, the gateway, and the RESTCONF client
  ({{fig-notif-seq}}), the text of each message being under its arrow,
  with numbered messages detailed in a separate figure, instead of a
  list of labeled messages.
* {{notifications}}: aligned on {{RFC8040}}: one stream per notification
  of the device, listed in "ietf-restconf-monitoring", with the location
  "/s/" followed by the path of the notification; the data of each event
  is within the "ietf-restconf:notification" container with an
  "eventTime" set by the gateway; no "event" field; an error is an HTTP
  error with "ietf-restconf:errors" instead of an "error" event. The
  target is restricted to notifications.
* {{notifications}}: rewritten after the format of an implemented
  gateway: a single form, a GET on "/s/" followed by a target in the
  XPath style (a notification or a notified data node), converted into
  a FETCH with Observe on the event stream of the device; each
  notification is an event named "notification" with its JSON data,
  a comment (": waiting") keeps the connection open, and an error is an
  event named "error". The subscription to the whole stream, the
  "eventTime" set by the gateway, and the "filter" query parameter were
  removed.
* {{architecture}}: the device addressed by a RESTCONF request is given
  by the host name of the request, the name of the device followed by
  the domain of the gateway (e.g., "device.example.com.gw.example.net"),
  and the "Host" of the examples follows this convention.
* {{notifications}}: each message of the examples is preceded by its
  sender and receiver, and the text states that the HTTP messages start
  at the margin and the CoAP messages are indented, since the RESTCONF
  GET and the CoAP GET on "/s" looked like the same request repeated.
* {{notifications}}: the location of a RESTCONF stream reuses the path
  of the event stream of the device ("/s"), followed, for the stream of
  a single notification, by the path of the notification in the XPath
  style ("/s/example-port:example-port-fault"), converted into a FETCH
  with its SID. The "filter" query parameter is kept for the other
  cases.
* {{notifications}}: new example of notifications: a RESTCONF GET on a
  stream with Server-Sent Events is converted into a CoAP Observe of the
  event stream of the device, each CORECONF notification into an event
  with an "eventTime" set by the gateway, and a "filter" designating
  notifications into a FETCH with their SIDs.
* {{device-discovery}}, {{resource-discovery}}: the second module of the
  examples is renamed example-port, the module of the notification
  example of {{I-D.ietf-core-comi}}, whose SIDs are in its range.
* {{resource-discovery}}: the text states explicitly which resource
  types and attributes are defined in {{I-D.ietf-core-comi}}
  ("core.c.ds", "core.c.dn", "core.c.yl", "ds") and which are new in
  this document ("core.c.ym", "ep").
* {{resource-discovery}}: the "ep" attribute is no longer added to each
  data node link; the gateway adds instead one link for each module,
  whose target is the datastore path followed by the module name and a
  colon (e.g., "/c/ietf-system:"), with the new resource type
  "core.c.ym" and the "ep" attribute giving the entry-point SID.
* {{device-discovery}}, {{resource-discovery}}: the second module of the
  examples is named other-module, and the "/.well-known/core" example
  shows the data nodes of both modules, with their "ep" attribute.
* {{resource-discovery}}: the location of a data node stays built from
  its SID, as required by {{I-D.ietf-core-comi}}, and the optional "ep"
  attribute gives the entry-point SID of its module, which is
  non-ambiguous, unlike a path in the XPath style.
* {{resource-discovery}}: new section, the gateway builds the
  "/.well-known/core" resource of {{I-D.ietf-core-comi}} (datastore,
  data nodes, and YANG library links) from the list of modules given by
  "ietf-coreconf-well-known".
* {{device-discovery}}: each entry of the list "module" carries the
  entry-point SID and an optional revision, a union of an integer
  (YYYYMMDD) and of the revision date string, to stay compact. Without
  revision, the gateway uses the latest SID file of the module.
* "SID File Retrieval": the local SID files are selected with the
  entry-point SID of the module, which is also the starting point of the
  DNS discovery.
* {{iana-considerations}}: namespace, module name, and SID range of
  "ietf-coreconf-well-known".
* {{bootstrap}}: added a paragraph explaining that a path in the XPath
  style is ambiguous, since the "ietf-" prefix of a module name does not
  always point to an official YANG data model, while a SID is
  non-ambiguous and leads to the YANG data model or to the SID file.
* {{scen-http}}: the sections on the constrained YANG library and on the
  costs on the constrained link are removed. The RESTCONF examples
  ({{scen-restconf}}) only summarize the CoAP messages, detailed with
  the simple HTTP gateway. {{constrained-yang-library}} gives the sizes
  of the answers of the library and of the list of modules.
* {{proposals}}: the proposal for CORECONF and the proposed
  simplifications are gathered in a single section at the end:
  proposals for CORECONF ({{comi-proposal}}), with the definition of
  "core.c.dm", and proposals for the gateway ({{gateway-well-known}}),
  which no longer repeat the definition of "core.c.dm" nor the context
  of the resource discovery. The gateway also builds the "core.c.es"
  link. The section "Fetching a Whole Module" is removed: the FETCH
  without argument on "/c" is kept.
* {{scen-http}}, {{scen-restconf}}: the section "Scenarios" is split
  into two first-level sections, "Scenarios for a Simple HTTP Client"
  and "Scenarios for a RESTCONF Client". The common hypotheses (device,
  conventions of the figures, sizes, SIDs of ietf-system) are given in
  the first one.
* {{rt-dm}}: the "core.c.dm" links also carry the attributes "ft", the
  SIDs of the supported features, and "rev", the revision of the module
  (YYYYMMDD), taken from the list of modules; their ABNF extends the
  link extensions of {{RFC6690}}. {{iana-considerations}}: registration
  of "ft" and "rev".
* {{acknowledgments}}: the support of the SCHC Chair from IMT Atlantique
  and Afnic is acknowledged.
* The draft is renamed draft-toutain-core-restconf-coreconf-gateway
  (was draft-imtguy-core-restconf-coreconf-gateway), also in the
  reference of the revision of the YANG module.
-->

# Acknowledgments {#acknowledgments}
{:numbered="false"}

This work has been supported by the SCHC Chair from IMT Atlantique
and Afnic.

The authors thank Claude (Anthropic) for rewriting parts of this
document in more correct English, for checking its consistency, for
writing the YANG module from the authors' design and validating it with
pyang, and for checking the examples: the CBOR encodings and the
SID-based locations against {{I-D.ietf-core-comi}}.
