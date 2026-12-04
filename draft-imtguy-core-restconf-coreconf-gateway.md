---
title: "A RESTCONF/CORECONF Gateway"
abbrev: "RESTCONF-CORECONF Gateway"
docname: draft-imtguy-core-restconf-coreconf-gateway-00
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
  RFC7959:
  I-D.toutain-t2trg-coreconf-m2m:
  RFC6690:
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
"device.example.com".

## Path Formats {#path-formats}

The gateway accepts two formats of path to designate the data: the
RESTCONF format, and a format in the XPath style. In both, the path is
made of YANG identifiers, and the gateway converts it into the same
CORECONF request, which uses the CBOR representation.

The example uses the module example-system, derived from ietf-system
{{RFC7317}} by adding the leaf firstname to the list user and to its
key. Since it is no longer ietf-system, the module has another name, and
its SIDs are assumed, starting from 61000. {{fig-tree-auth}} gives the
YANG tree diagram {{RFC8340}} of the part of the module used by the
example, with the SID of each node at the left of the tree.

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

In the following example, the path designates the leaf algorithm of the
authorized key "admin" of the user whose name is "the sponge" and whose
first name is "bob". It crosses two lists: the list user has a key made
of two leaves, name and firstname, in this order, and the list
authorized-key has the key name. The gateway converts the path into a
FETCH carrying one instance-identifier, made of the SID of the leaf
followed by the keys of the lists crossed by the path, from the
outermost to the innermost, and in the order of the key statement within
a list ({{Section 6.13.1 of RFC9254}}). The line breaks inside the paths
are only added for readability.

### RESTCONF Format {#path-restconf}

The RESTCONF requests designate the data with a URI path made of YANG
identifiers, the keys of a list entry following the "=" character,
separated by commas when the key has several leaves
({{Section 3.5.3 of RFC8040}}), and carry the data in JSON or XML.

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
({{Section 4.8.3 of RFC8040}}) can select several nodes of the target. In
the following example, it selects the leaves algorithm and key-data of
the same list entry. The gateway converts the request into a FETCH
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

## Example {#example}

The editing examples use the module example-system of {{path-formats}},
with the SIDs of {{fig-tree-auth}}. The other examples use the module
ietf-system {{RFC7317}}, with the SIDs assigned in
{{I-D.ietf-core-comi}}: system-state/clock/current-datetime is SID 1723,
ntp/server (a list keyed by name) is SID 1756, name is SID 1759, prefer
is SID 1760, udp is SID 1761 and address is SID 1762. The gateway finds
these SIDs, the keys of the lists, and the types of the keys in the SID
file with the SID extensions. The YANG identifiers of the RESTCONF path
are replaced by SIDs, and each predicate value is converted into CBOR
according to the type of the key.

### Editing a list entry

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

# Bootstrap and SID File Discovery {#bootstrap}

Before it can convert a request, the gateway has to know which CORECONF
device is addressed, which YANG modules this device implements, and
which SID files describe them.

A RESTCONF path, like an XPath expression, is ambiguous: it identifies
the modules by their names. For IETF YANG data models, the prefix
"ietf-" in a module name can point to an official YANG data model, but
this is not always the case: only the modules published by the IETF are
registered in the IANA "YANG Module Names" registry, and nothing
prevents another organization from using a similar name. On the
contrary, a SID is non-ambiguous: it belongs to a range allocated to a
single organization {{RFC9595}}, and it can easily lead to the YANG data
model or to the SID file, for instance through the DNS
{{I-D.toutain-core-sid-encoding}}.

## Device Discovery {#device-discovery}

{{I-D.ietf-core-comi}} discovers the resources of a CORECONF device with
the CoRE Link Format {{RFC6690}}, through "/.well-known/core". This
discovery suits the RESTCONF side of the gateway, but it is difficult
to put on a constrained device: the CoRE Link Format is a text format,
which is not compact, and it identifies the YANG modules by their
names.

This document defines instead the YANG module "ietf-coreconf-well-known"
({{well-known-module}}). Its list "module" gives the YANG modules
implemented by the device, each identified by its entry-point SID
{{RFC9595}}, that is the SID assigned to the module itself. The SID of
this list is well-known (TBD4): the gateway
retrieves it with a FETCH on the datastore resource of the device, and
determines what the device does without any prior knowledge of it. The
datastore resource is configured in the gateway, and is "/c" by default.

Each entry may also give the revision of the module, so that the
gateway selects the matching SID file. The revision is optional, since
it makes the list larger: when it is absent, the gateway uses the latest
SID file of the module, which is valid for the previous revisions, a SID
never changing its meaning. To stay compact, the revision is a union of
an integer made of the year, the month, and the day of the revision date
(YYYYMMDD), encoded in 5 bytes in CBOR, and of the revision date string
(YYYY-MM-DD), encoded in 11 bytes. Both are encoded without CBOR tag
{{RFC9254}}, the major type distinguishing them.

The following example uses a device that implements, in addition to
"ietf-coreconf-well-known", the module ietf-system, whose SIDs are
assigned from 1700, and the module coreconf-m2m
{{I-D.toutain-t2trg-coreconf-m2m}}, whose SIDs are assigned from 62000.
The device gives the revision 2014-08-06 of ietf-system, and no
revision for coreconf-m2m. The SIDs of the leaves "entry-point" and
"revision" are assumed to be TBD4+1 and TBD4+2.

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
      2 : 20140806         / revision (TBD4+2): 2014-08-06 /
    },
    {
      1 : 62000            / entry-point (TBD4+1): coreconf-m2m /
    }
  ]
}
~~~~

When the gateway needs the features or the deviations of the
modules, it can read the YANG library
{{I-D.ietf-core-yang-library}} of the device with CORECONF, once the SID
file of the YANG library is known.

## SID File Retrieval {#sid-file-retrieval}

The gateway needs, for each module of the device, the SID file with the
SID extensions {{I-D.toutain-core-sid-extension}}. The sid-extensions
leaf of the header of the file indicates that the items carry type
information and keys. A SID file without this indication does not give
the keys of the lists and the types of the leaves, and cannot be used
to convert the predicates of a URI.

The gateway obtains the SID files in the following order:

1. The SID files stored locally in the gateway, selected with the
   entry-point SID of the module. The files are put there by the
   operator, for instance when the device is installed.

2. When no local file matches, the gateway discovers the SID file with
   the DNS {{I-D.toutain-core-sid-encoding}}. From the entry-point SID
   of the module, the gateway builds the SID DNS name and queries its
   TXT records. The "repository" key gives the location of the SID
   repository from which the file is retrieved. A SID that is not an
   entry point, received for instance in a response of the device, can
   also be resolved: its records give the entry-point SID of its module,
   which is then queried in turn.

3. If the DNS does not return a result, the discovery fails and the
   gateway cannot serve the module. It answers the RESTCONF requests on
   this module with an error.

A SID, once published, never changes its meaning. The gateway can
therefore keep the SID files it retrieved, and the DNS answers, without
having to check them again for the revision of the module.

The gateway also needs the YANG module of each SID file, identified by
the "module-name" and "module-revision" of the header of the SID file.
It gives the XML namespace of the module, which is required to build the
"ietf-yang-library" module that RESTCONF clients expect {{RFC8040}}. The
YANG modules are obtained in the same way as the SID files.

A module name cannot be guaranteed to be unique, in particular in an
industrial context: the developers of modules are only recommended to
choose names with a low probability of collision
({{Section 5.1 of RFC7950}}). The gateway therefore links the YANG
module and the SID file to the entry-point SID of the module, and not
only to its name. A RESTCONF request only gives a module name, which is
resolved among the modules of the addressed device: the name gives the
entry-point SID, and then both files. This is not ambiguous, since all
module names are unique within a server
({{Section 5.1 of RFC7950}}).

# Resource Discovery {#resource-discovery}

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
  TBD4 : [               / module (well-known SID) /
    { 1 : 1700,          / entry-point: ietf-system /
      2 : 20140806 },    / revision /
    { 1 : 62000 }        / entry-point: coreconf-m2m /
  ],
  62002 : { ... },       / bootstrap /
  62011 : { ... },       / characteristics /
  62056 : { ... },       / transducers /
  ...                    / data nodes of ietf-system /
}
~~~~
{: #fig-ds-get title="Reading the full datastore"}

A client that uses a FETCH instead of a GET does not learn anything
from the "core.c.ds" resource type: a FETCH lists the SIDs requested,
and this discovery does not give any of them. The best strategy is then
to FETCH the well-known SID of the list of modules (TBD4) of
"ietf-coreconf-well-known" ({{device-discovery}}), to learn which
modules exist on the device.

### YANG Library (core.c.yl) {#rt-yl}

The constrained YANG library {{I-D.ietf-core-yang-library}} is an
expired proposal, from which "ietf-coreconf-well-known"
({{well-known-module}}) is inspired. The YANG library lists the modules
present in the device. No SID is allocated to it yet:
{{I-D.ietf-core-comi}} assumes the SID 2351, written "kv" in the base64
notation.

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

In addition to the modules, the library gives their features and
deviations, and the datastores. Its module
"ietf-constrained-yang-library" identifies each module by its SID, with
an optional revision. From this information, a client can infer the data
nodes that the device supports.

### Data Node Resources (core.c.dn) {#rt-dn}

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

The response contains one link for each data node implemented by the
device. In the example, "a6" and "a7" stand for the SIDs 1722
(boot-datetime) and 1723 (current-datetime) of the module ietf-system,
and "PI7" for the SID 62011 (characteristics) of the module
coreconf-m2m. A client can then check that a data node is present,
without reading the YANG library.

A link designates a data node, and not one of its instances: it does
not give the keys of the lists. Neither does it give the module of the
node, which has to be deduced from the SID. The list of links may become
very long; an implementation should then offer a way to obtain it with
several GET requests, for instance with pagination. How a SID is written
in a path segment is still an open issue of {{I-D.ietf-core-comi}}.

### Event Stream Resource (core.c.es) {#rt-es}

~~~~
GET /.well-known/core?rt=core.c.es

2.05 Content
Content-Format: 40 (application/link-format)

</s>;rt="core.c.es"
~~~~
{: #fig-rt-es title="Discovery of the event stream"}

The response gives the event stream resources, from which the client
receives the YANG notifications. A server has a default stream, and may
add others for different needs.

The client subscribes with a GET carrying the Observe option {{RFC7641}}
on the stream. Each response contains a CBOR sequence of zero or more
notifications. To receive only some of them, the client uses a FETCH
with the Observe option, whose payload lists their identifiers; a server
that does not support filtering ignores this list and sends all the
notifications.

None of these four resource types lists the YANG modules of the device,
which are only given by the YANG library.

# Scenarios {#scenarios}

This section studies the use of "/.well-known/core" and its impact on a
constrained device, in terms of exchange volume and of number of round
trips (RTT) that the gateway needs to get the information from the
device.

We study several scenarios, in which a client outside of the constrained
network accesses the data of the device through the gateway.

In all of them, the device contains a YANG module which describes it,
either "ietf-coreconf-well-known" ({{well-known-module}}) or the
constrained YANG library {{I-D.ietf-core-yang-library}}, and the modules
coreconf-m2m {{I-D.toutain-t2trg-coreconf-m2m}} and ietf-system
{{RFC7317}}.

We limit the interaction with the devices to FETCH and iPATCH. In the
figures, the HTTP messages start at the margin, and the CoAP messages,
exchanged with the device, are indented.

The number above an arrow between the device and the gateway is the size
in bytes of the CoAP message, with a token of 2 bytes, without UDP, IP,
and security headers. These sizes are estimates: the well-known SIDs are
assumed to be encoded on 3 bytes, and the data values are illustrative.
The scenarios are shown with "ietf-coreconf-well-known"; {{ds-yl}} gives
what changes with the constrained YANG library.

## Reading the Datastore {#case-ds}

In this first case, the client has asked for the datastore resource
(rt="core.c.ds"), and then reads the whole datastore. For a RESTCONF
client, the search for the root of the API and for "ietf-yang-library"
precedes the access to the data; these steps are expected to be the same
in all the cases.

### Textual Form of CORECONF {#ds-textual}

In this scenario, the client uses HTTP and wants textual data, but
remains in the CORECONF world. It also understands the CoRE Link Format,
and follows the same steps as a CORECONF client, with the same
resources: the gateway only replaces CBOR by JSON, and the SIDs by the
names ({{fig-ds-text}}).

~~~~
 Device   Gateway    HTTP
                    client
   |        |        |
   |        |<-------|  GET /.well-known/core?rt=core.c.ds HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/link-format
   |        |        |
   |        |        |  </c>;rt="core.c.ds";ds=1029
   |        |        |
   |        |<-------|  GET /c HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |  Accept: application/yang-data+json
   |  14 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    Content-Format: TBD2
   |        |        |    TBD4          / list of modules /
   |  30 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Content-Format: TBD3
   |        |        |    {TBD4 : [{1 : 1700, 2 : 20140806},
   |        |        |             {1 : 62000}]}
   |        |        |
   |        |        |  [ Gateway only: reads the .sid and .yang
   |        |        |    files of 1700 and 62000 to find their
   |        |        |    top-level data nodes ]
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

The gateway answers the discovery without any exchange with the device,
since it knows the path of the datastore. The GET of the client on "/c"
is converted into two FETCH on the constrained link: one for the list of
modules, and one for their data.

The gateway first retrieves the list of modules with a FETCH, and then
requests, with another FETCH, the data nodes that their SID files give
at the top level. A data node which the device does not support, or
which has no value, is returned as undefined {{I-D.ietf-core-comi}}, and
the gateway omits it.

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
a GET. {{fetch-module}} removes this need.

### Full RESTCONF Client {#ds-restconf}

In this scenario, we study how a RESTCONF gateway can interact with a
CORECONF device. The client is an ordinary RESTCONF client, which does
not know that the device uses CORECONF: it uses neither
"/.well-known/core" nor "/c" ({{fig-ds-restconf}}). The gateway sends
the same FETCH to the device as in {{ds-textual}}.

~~~~
 Device   Gateway  RESTCONF
                    client
   |        |        |
   |        |<-------|  GET /.well-known/host-meta HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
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
   |  14 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    Content-Format: TBD2
   |        |        |    TBD4          / list of modules /
   |  30 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Content-Format: TBD3
   |        |        |    {TBD4 : [{1 : 1700, 2 : 20140806},
   |        |        |             {1 : 62000}]}
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/yang-data+json
   |        |        |
   |        |        |  {"ietf-yang-library:yang-library": {...}}
   |        |        |
   |        |<-------|  GET /restconf/data HTTP/1.1
   |        |        |
   |        |        |  [ Gateway only: reads the .sid and .yang
   |        |        |    files of 1700 and 62000 to find their
   |        |        |    top-level data nodes ]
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
   |        |        |  {"ietf-restconf:data": {
   |        |        |    "coreconf-m2m:bootstrap": {...},
   |        |        |    "coreconf-m2m:characteristics": {...},
   |        |        |    "coreconf-m2m:transducers": {...},
   |        |        |    ...}}
   |        |        |
~~~~
{: #fig-ds-restconf title="Full RESTCONF client, with ietf-coreconf-well-known"}

The gateway has more work to do in this scenario:

1. It answers the search for the root of the RESTCONF API
   ({{Section 3.1 of RFC8040}}) without any exchange with the device.

2. It builds the module "ietf-yang-library" {{RFC8525}}, which the
   device does not implement, from the list of modules of the device,
   the SID files, and the YANG modules.

3. It converts the request on "/restconf/data" into a FETCH of the data
   nodes of these modules, and returns the data in the
   "ietf-restconf:data" container.

### With the Constrained YANG Library {#ds-yl}

When the device implements the constrained YANG library instead of
"ietf-coreconf-well-known", only the first exchange with the device
changes, in both scenarios: the gateway requests the SID of the library,
and the answer is larger ({{fig-ds-yl}}). The library of the figure only
lists the same two modules, to compare the two solutions with the same
content. Its SIDs are not allocated: 2351 is the value assumed by
{{I-D.ietf-core-comi}}, and the deltas are illustrative.

~~~~
 Device   Gateway
   |        |
   |  14 B  |
   |<-------|  FETCH /c
   |        |  Content-Format: TBD2
   |        |  2351                  / yang-library /
   |        |
   |  61 B  |
   |------->|  2.05 Content
   |        |  Content-Format: TBD3
   |        |  {2351 : {
   |        |    3 : h'01020304',                  / checksum /
   |        |    4 : [{1 : 1029, 2 : 0}],          / datastore /
   |        |    7 : [{10 : 0,                     / module-set /
   |        |          11 : [{3 : 1700, 6 : h'20140806'},
   |        |                {3 : 62000}]}],
   |        |    29 : [{1 : 0, 2 : [0]}]}}         / schema /
   |        |
~~~~
{: #fig-ds-yl title="First exchange with the constrained YANG library"}

The client sees little difference. In the textual form, the answer
contains the library instead of the list of modules. A RESTCONF gateway
builds "ietf-yang-library" from the library, which also gives the
features and the deviations of the modules.

### Cost on the Constrained Link {#ds-cost}

In both scenarios, two requests are sent on the constrained link. For
the RESTCONF client, this assumes that the gateway keeps the list of
modules that it retrieved to build "ietf-yang-library"; otherwise it has
to request it again. {{tbl-ds-cost}} gives the size of these two
requests and of their answers, and the number of round trips without
block-wise transfer and with blocks of 64 bytes {{RFC7959}}.

| Description of the modules | Bytes | Round trips | With blocks |
|----------------------------|------:|------------:|------------:|
| ietf-coreconf-well-known   |   242 |           2 |           4 |
| Library, same modules      |   273 |           2 |           4 |
| Library, all modules       |   363 |           2 |           6 |
{: #tbl-ds-cost title="Cost of reading the datastore of the device"}

"Library, all modules" is a library which also lists itself,
"ietf-coreconf", and the imported modules.

## Reading a List Entry {#case-predicate}

In this second case, the client reads one entry of a list, designated by
a predicate in the path: the NTP server "tic.nrc.ca" of ietf-system. The
list ntp/server (SID 1756) has the key name; the other SIDs are those of
{{example}}. The values are illustrative.

### Textual Form of CORECONF {#pred-textual}

CORECONF does not designate the data with a URI. For this textual form,
this document appends to the path of the datastore, "/c", the path of
the data with predicates, written `[key='value']` as in the
instance-identifiers of {{Section 6.11 of RFC7951}}. Unlike the RESTCONF
form, the predicates name the keys. The square brackets are
percent-encoded in the request {{RFC3986}}; the figure shows them
decoded for readability ({{fig-pred-text}}).

~~~~
 Device   Gateway    HTTP
                    client
   |        |        |
   |        |<-------|  GET /c/ietf-system:system/ntp/
   |        |        |    server[name='tic.nrc.ca'] HTTP/1.1
   |        |        |  Host: device.example.com.gw.example.net
   |        |        |  Accept: application/yang-data+json
   |        |        |
   |        |        |  [ Gateway only: finds 1756 and the type
   |        |        |    of its key in the SID file of 1700 ]
   |  26 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    Content-Format: TBD2
   |        |        |    [1756, "tic.nrc.ca"]  / server /
   |  46 B  |        |
   |------->|        |    2.05 Content
   |        |        |    Content-Format: TBD3
   |        |        |    {1756 : {3 : "tic.nrc.ca",  / name /
   |        |        |             4 : true,          / prefer /
   |        |        |             5 : {1 :           / udp /
   |        |        |               "132.246.11.231"}}}
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  Content-Type: application/yang-data+json
   |        |        |
   |        |        |  {"ietf-system:server": [{
   |        |        |    "name": "tic.nrc.ca",
   |        |        |    "prefer": true,
   |        |        |    "udp": {"address": "132.246.11.231"}}]}
   |        |        |
~~~~
{: #fig-pred-text title="Reading a list entry: textual form of CORECONF"}

The figure assumes that the gateway already has the list of modules of
the device, which gives the entry-point SID of ietf-system from its
name. A single request is sent on the constrained link: the SID of the
list and the value of its key designate the entry, and no other data
node has to be listed. The SID file needs the SID extensions
{{I-D.toutain-core-sid-extension}}, which give the keys of the list and
their types.

### Full RESTCONF Client {#pred-restconf}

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
   |  26 B  |        |
   |<-------|        |    FETCH /c
   |        |        |    [1756, "tic.nrc.ca"]
   |  46 B  |        |
   |------->|        |    2.05 Content
   |        |        |    {1756 : {...}}
   |        |        |
   |        |------->|  HTTP/1.1 200 OK
   |        |        |  {"ietf-system:server": [{...}]}
   |        |        |
~~~~
{: #fig-pred-restconf title="Reading a list entry: full RESTCONF client"}

### Cost on the Constrained Link {#pred-cost}

The request on the entry and its answer represent 72 bytes, in one round
trip. When the gateway does not have the list of modules yet, it has to
request it first ({{tbl-pred-cost}}). With blocks of 64 bytes, each
message of the table fits in one block.

| Gateway state                       | Bytes | Round trips |
|-------------------------------------|------:|------------:|
| List of modules known               |    72 |           1 |
| List from ietf-coreconf-well-known  |   116 |           2 |
| List from the library, same modules |   147 |           2 |
{: #tbl-pred-cost title="Cost of reading a list entry"}

# Proposed Simplifications {#simplifications}

## Resource Built by the Gateway {#gateway-well-known}

The gateway can build, on behalf of the device, the "/.well-known/core"
resource defined in {{I-D.ietf-core-comi}}, from the information
provided by "ietf-coreconf-well-known". A CORECONF client can then
discover the resources of the device with the CoRE Link Format
{{RFC6690}}, while the device itself only implements the compact list
of its modules.

The gateway builds the following links. The resource types
"core.c.ds", "core.c.dn", and "core.c.yl", and the "ds" attribute, are
defined in {{I-D.ietf-core-comi}}. The resource type "core.c.ym" and the
"ep" attribute are new, and defined by this document.

* The datastore resource (rt="core.c.ds", defined in
  {{I-D.ietf-core-comi}}): the path is the one configured in the
  gateway, "/c" by default, and the "ds" attribute is 1029, the SID of
  the unified datastore.

* The YANG modules (rt="core.c.ym", new in this document): one link for
  each module of the list, described below.

* The data node resources (rt="core.c.dn", defined in
  {{I-D.ietf-core-comi}}): for each module of the list, the gateway
  takes the data nodes of its SID file, and builds the location of each
  of them from its SID, encoded as specified in {{I-D.ietf-core-comi}}.

* The YANG library (rt="core.c.yl", defined in {{I-D.ietf-core-comi}}):
  only when the list contains the entry-point SID of the YANG library
  {{I-D.ietf-core-yang-library}}.

The locations of the data nodes are built from their SIDs, as required
by {{I-D.ietf-core-comi}}, and a client that receives them does not know
which modules the device implements. The gateway therefore adds one
link for each module. Its target is the datastore path followed by the
name of the module and a colon, as in a path in the XPath style, for
instance "/c/ietf-system:". The new resource type "core.c.ym" indicates
that the target is a YANG module, and the new "ep" attribute gives its
entry-point SID, as listed in "ietf-coreconf-well-known". The name is
easy to read, but ambiguous ({{bootstrap}}); the entry-point SID is
non-ambiguous, and leads the client to the YANG module and to the SID
file, for instance through the DNS {{I-D.toutain-core-sid-encoding}}.

~~~~
link-extension    = ( "ep" "=" sid )
                    ; entry-point SID of the module
sid               = 1*DIGIT
~~~~

In the following example, the device implements the two modules of
the example of {{device-discovery}}: ietf-system (entry point 1700),
whose SID file gives the data nodes boot-datetime (SID 1722) and
current-datetime (SID 1723), and coreconf-m2m (entry point 62000), whose
SID file gives, among others, the data nodes bootstrap (SID 62002),
characteristics (SID 62011), and transducers (SID 62056).

~~~~
GET /.well-known/core?rt=core.c.ds

2.05 Content
Content-Format: 40 (application/link-format)

</c>;rt="core.c.ds";ds=1029

GET /.well-known/core?rt=core.c.ym

2.05 Content
Content-Format: 40 (application/link-format)

</c/ietf-system:>;rt="core.c.ym";ep=1700,
</c/coreconf-m2m:>;rt="core.c.ym";ep=62000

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
~~~~

## Fetching a Whole Module {#fetch-module}

This document extends the FETCH of {{I-D.ietf-core-comi}}: the
entry-point SID of a module may be used as an identifier, and then
designates all the data of this module. The client can thus read a
module with the only SID that the list of modules gives, without knowing
its data nodes.

The answer is a map with the entry-point SID as key. Its value is a map
of the top-level data nodes of the module which have a value, whose keys
are the deltas from the entry-point SID {{RFC9254}}. Remote procedure
calls and notifications are not data nodes, and are not returned. The
data nodes that the module adds to the tree of another module with an
"augment" statement are returned with this other module.

In the following example, the device of {{device-discovery}} returns the
module coreconf-m2m, whose data nodes bootstrap, characteristics, and
transducers have the SIDs 62002, 62011, and 62056.

~~~~
FETCH /c
Content-Format: TBD2 (application/yang-identifiers+cbor-seq)

62000                  / coreconf-m2m (entry point) /

2.05 Content
Content-Format: TBD3 (application/yang-instances+cbor-seq)

{
  62000 : {            / coreconf-m2m /
     2 : { ... },      / bootstrap (SID 62002) /
    11 : { ... },      / characteristics (SID 62011) /
    56 : { ... }       / transducers (SID 62056) /
  }
}
~~~~
{: #fig-fetch-module title="Reading a whole module"}

The gateway then reads the whole device with the list of modules and a
single FETCH listing their entry-point SIDs (1700 and 62000 in the
example). It only uses what the device gave: the SID and YANG files are
needed afterwards, to translate the SIDs into names.

A device which does not implement this extension returns the CBOR value
undefined for the entry-point SID, as for any identifier that it does
not support {{I-D.ietf-core-comi}}. The gateway then lists the top-level
data nodes, as in {{scenarios}}.

# YANG Module for the Well-Known List of Modules {#well-known-module}

The tree diagram of the module is:

~~~~
module: ietf-coreconf-well-known
  +--ro module* [entry-point]
     +--ro entry-point    sid:sid
     +--ro revision?      compact-revision
~~~~

~~~~ yang
<CODE BEGINS> file "ietf-coreconf-well-known@2026-11-26.yang"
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

  revision 2026-11-26 {
    description
      "Initial revision.";
    reference "draft-imtguy-core-restconf-coreconf-gateway";
  }

  typedef compact-revision {
    type union {
      type uint32 {
        range "10000101..99991231";
      }
      type sid:revision-identifier;
    }
    description
      "Revision of a module, either as an integer made of the
       year, the month, and the day of the revision date
       (YYYYMMDD), or as the revision date string (YYYY-MM-DD).";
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
    leaf revision {
      type compact-revision;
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

* register the resource type "core.c.ym" (YANG module) in the
  "Resource Type (rt=) Link Target Attribute Values" registry
  {{RFC6690}};
* register the "ep" attribute in the "Target Attributes" registry
  {{RFC9423}};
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

# Changes {#changes}

* Initial version.
* {{example}}: the examples "URI with a predicate" and "Node below a list
  entry" on the NTP servers of ietf-system were removed, since
  {{path-formats}} covers them; the PUT and DELETE examples now use the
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
* {{path-formats}}: the column of the SIDs in {{fig-tree-auth}} has the
  heading "SID".
* {{path-formats}}: the module of the example, ietf-system with firstname
  added to the list user and to its key, is renamed example-system, since
  it is no longer ietf-system; its SIDs are assumed from 61000, and are
  given at the left of the YANG tree ({{fig-tree-auth}}).
* {{path-formats}}: the SID of each node is given at the right of the
  YANG tree of the example ({{fig-tree-auth}}).
* {{path-formats}}: the YANG tree diagram of the part of ietf-system used
  by the example, with firstname added to the list user and to its key,
  is given at the head of the example ({{fig-tree-auth}}).
* {{path-formats}}: the "fields" query parameter is removed from the
  example, which designates the single leaf algorithm, converted into a
  FETCH with one instance-identifier; the XPath format only has a URI
  path, without query string.
* {{path-formats}}: the example uses a list user whose key has two
  leaves, name ("the sponge") and firstname ("bob"), the module being
  modified as in {{Section 6.13.1 of RFC9254}}; the keys are separated by
  a comma in the RESTCONF format, and given by one predicate per leaf in
  the XPath format.
* {{path-formats}}: new section with two subsections, the RESTCONF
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
* {{introduction}}: the last paragraph states that the document describes
  how a CORECONF interface interacts with HTTP, either with a web
  browser, through pages in HTML, or with a RESTCONF client.
* {{architecture}}, {{bootstrap}}, {{pred-textual}}: a RESTCONF path
  gives the keys after "=", while the textual form of CORECONF uses
  predicates.
* {{scenarios}}: one subsection for each case; new case reading a list
  entry designated by a predicate ({{case-predicate}}).
* {{scenarios}}: the two scenarios are in a first-level section, with
  the two hypotheses on the device, followed by a section for the
  proposed simplifications ({{simplifications}}); the figures
  show that the gateway reads the SID and YANG files to find the
  top-level data nodes to request.
* {{fetch-module}}: new, a FETCH of the entry-point SID of a module
  returns all its data.
* {{sid-file-retrieval}}: the gateway also needs the YANG modules, for
  their XML namespace; the YANG module and the SID file are linked to
  the entry-point SID of the module, since a module name is not
  guaranteed to be unique.
* {{device-discovery}}, {{resource-discovery}}: the examples use a device
  implementing ietf-system and coreconf-m2m, instead of the module
  example-port.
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
  arrow in the time sequence diagram, which replaces the figure detailing
  the messages.
* {{notifications}}: the example is shown as a time sequence diagram
  between the device, on the left, the gateway, and the RESTCONF client
  ({{fig-notif-seq}}), the text of each message being under its arrow, with numbered messages detailed in
  a separate figure, instead of a list of labeled messages.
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
  stream with Server-Sent Events is converted into a CoAP Observe of
  the event stream of the device, each CORECONF notification into an
  event with an "eventTime" set by the gateway, and a "filter" designating
  notifications into a FETCH with their SIDs.
* {{device-discovery}}, {{resource-discovery}}: the second module of the
  examples is renamed example-port, the module of the notification
  example of {{I-D.ietf-core-comi}}, whose SIDs are in its range.
* {{resource-discovery}}: the text states explicitly which resource types
  and attributes are defined in {{I-D.ietf-core-comi}} ("core.c.ds",
  "core.c.dn", "core.c.yl", "ds") and which are new in this document
  ("core.c.ym", "ep").
* {{resource-discovery}}: the "ep" attribute is no longer added to each
  data node link; the gateway adds instead one link for each module,
  whose target is the datastore path followed by the module name and a
  colon (e.g., "/c/ietf-system:"), with the new resource type
  "core.c.ym" and the "ep" attribute giving the entry-point SID.
* {{device-discovery}}, {{resource-discovery}}: the second module of the
  examples is named other-module, and the "/.well-known/core" example
  shows the data nodes of both modules, with their "ep" attribute.
* {{resource-discovery}}: the location of a data node stays built from its
  SID, as required by {{I-D.ietf-core-comi}}, and the optional "ep"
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
* {{sid-file-retrieval}}: the local SID files are selected with the
  entry-point SID of the module, which is also the starting point of the
  DNS discovery.
* {{iana-considerations}}: namespace, module name, and SID range of
  "ietf-coreconf-well-known".
* {{bootstrap}}: added a paragraph explaining that a path in the XPath
  style is ambiguous, since the "ietf-" prefix of a module name does not
  always point to an official YANG data model, while a SID is
  non-ambiguous and leads to the YANG data model or to the SID file.

# Acknowledgments {#acknowledgments}
{:numbered="false"}

The authors thank Claude (Anthropic) for rewriting parts of this
document in more correct English, for checking its consistency, for
writing the YANG module from the authors' design and validating it with
pyang, and for checking the examples: the CBOR encodings and the
SID-based locations against {{I-D.ietf-core-comi}}.
