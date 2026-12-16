{% import "includes/ui.tera" as ui %}
{% import "includes/links.tera" as links %}

{{ links::include() }}


# Data Structures

For the purposes of interoperability, this specification defines data structures using the data
model defined by the DID core v1.1 specification {{#cite DID-CORE}}.

Concrete representations of these data structures MUST conform to the JSON-LD 1.1 specification {{#cite JSON-LD}}.

All SHA-256 hashes {{#cite SHA256}} that appear in concrete representations of these data structures
MUST be encoded as a string using `"base64url"` {{#cite RFC4648}} encoding without padding.

A `base64url` value in these data structures is canonical if it is the `base64url` encoding, without padding, of some sequence of bytes ({{#cite RFC4648}} Section 3.5). So a value that contains `=`, a character outside the `base64url` alphabet, or non-zero pad bits is not canonical.


## BTCR2 Context { #btcr2-context }

`https://btcr2.dev/context/v1` identifies the JSON-LD context {{#cite JSON-LD}} that
defines the terms this specification adds to DID documents, [BTCR2 Updates][BTCR2
Unsigned Update (data structure)] and [Sidecar Data][Sidecar Data (data structure)]. The
context is the file [context/v1.jsonld](context/v1.jsonld) published with this
specification.

- The context is published at `https://btcr2.dev/context/v1` and served with the media
  type `application/ld+json`, as `https://www.w3.org/ns/did/v1` is for DID Core.
- It is RECOMMENDED that processors build the context in, compiled or loaded from a local
  copy, rather than dereference the URL at each use.
- Once version 1.0 of this specification is released, the content at this URL is not
  changed; later changes are published at `https://btcr2.dev/context/v2`. Until then, the
  context may change along with this specification, and so may its digest.
- The SHA-256 digest of the context file, in hexadecimal, is
  `190722f2e7b5677107241fbed2f45f87b42de16f330a463d8de70d42f7683d4c`. This digest is
  informative: it lets an implementer check a built-in copy.

The context defines terms in the namespace `https://btcr2.dev/ns#`, described by the
vocabulary at `https://btcr2.dev/ns` ([context/ns.jsonld](context/ns.jsonld)). A term that
already has an IRI keeps it: `serviceEndpoint` on a beacon service is defined by the DID
v1.1 context. The type URLs of the [errors](errors.md) are in the same namespace, and the
vocabulary describes them too.

[Sidecar Data][Sidecar Data (data structure)] carries JSON documents that resolution
checks against on-chain hashes. JSON-LD processing may rewrite a node value without changing
its meaning, which changes its hash, so every Sidecar Data field (`genesisDocument`,
`updates`, `casUpdates`, `smtProofs`) is a JSON literal (`@type: @json`), as DID v1.1 does
for `publicKeyJwk`.


## DID Document { #did-document }

A DID document is a map data structure defined by the DID core v1.1 specification {{#cite
DID-CORE}}.

For this specification, a DID document's conformance to DID Core v1.1 {{#cite DID-CORE}} does not include checking a verification method or a service against the definition of its `type`. DID Core v1.1 takes both from Controlled Identifiers v1.0 {{#cite CONTROLLED-IDENTIFIERS}}, which leaves the material of a verification method to the specification of its type and lets each service type add and restrict properties. A resolver checks the material only of the verification method that signs a [BTCR2 Signed Update] ([Check `update.proof`](operations/resolve.md#check-update-proof)), and applies this specification's own rules to its beacon services ([Find Beacon Signals](operations/resolve.md#find-beacon-signals)).

The following properties MUST be included:

- `@context`: A context array containing the following context URLs:
  - `"https://www.w3.org/ns/did/v1.1"`
  - `"https://btcr2.dev/context/v1"` ([BTCR2 Context])
- `id`: The `did`.

It can optionally include one or more of the following properties:

- `verificationMethod`: A set of verification method objects.
- `assertionMethod`: A set of references to verification methods or embedded verification method
  objects to be used for assertions.
- `capabilityInvocation`: A set of references to verification methods or embedded verification
  method objects to be used for capability invocations.
- `service`: An array of service objects.
  - [BTCR2 Beacons][BTCR2 Beacon] are declared as DID services using the service `type` specified in
    [Beacons Table 1: Beacon Types].

Verification method references in this document MAY be relative DID URLs. DID Core v1.1 {{#cite DID-CORE}} permits this. Implementations MUST resolve a relative DID URL against the document `id` before they compare that URL with another reference. [^1]

A resolver parses only one URL in a DID document. That URL is the `serviceEndpoint` of a [BTCR2 Beacon] service, and the resolver parses it as a [Beacon Address]. A resolver MAY treat all other URLs in the document as opaque strings. [^2]

[^1]: When an implementation resolves a relative DID URL against a DID base, the result cannot contain an authority component. The result therefore cannot contain a host. See DID Core v1.1 {{#cite DID-CORE}} for the resolution algorithm and for the components that a relative DID URL can contain.

[^2]: A DID document can contain a URL with a host. Examples are an `alsoKnownAs` value, a service `id`, and the `serviceEndpoint` of a service that is not a [BTCR2 Beacon]. A resolver does not use these values when it builds the update history. A [Beacon Address] is a Bitcoin address and has no host. A resolver that conforms to this specification therefore does not parse a host and does not need IDNA tables. This rule applies to the resolver, and does not change the requirements of DID Core v1.1 {{#cite DID-CORE}} or of a JSON-LD processor {{#cite JSON-LD}}.

In order for this DID document to be updatable, controllers must include at least one
verification method with a capability invocation verification relationship and at least one
[BTCR2 Beacon] service.


## Genesis Document { #genesis-document }

A [Genesis Document] is a [DID document (data structure)] with the identifier set to the
placeholder value (`did:btcr2:_`).

{% set hide_text = `` %}
{% set ex_genesis_document =
`
~~~json
{{#include example-data/genesis-document.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="genesis-document-example",
  example=ex_genesis_document,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## Initial DID Document { #initial-document }

An [Initial DID Document] is a conformant [DID document (data structure)].

{% set hide_text = `` %}
{% set ex_initial_did_document =
`
~~~json
{{#include example-data/initial-did-document.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="initial-did-document-example",
  example=ex_initial_did_document,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## BTCR2 Unsigned Update { #btcr2-unsigned-update }

A [BTCR2 Unsigned Update] is a Map data structure with the following properties:

SHA-256 hashes {{#cite SHA256}} (`targetHash` and `sourceHash`) MUST be produced using the [JSON Document Hashing] algorithm and MUST be encoded using `"base64url"` {{#cite RFC4648}} encoding without padding.

- `@context`: A context array. It MUST contain exactly the following context URLs, in this order:
  - `"https://w3id.org/json-ld-patch/v1"`
  - `"https://w3id.org/zcap/v1"`
  - `"https://w3id.org/security/data-integrity/v2"`
  - `"https://btcr2.dev/context/v1"` ([BTCR2 Context])

  A change to the membership or the order of this array changes the hash that the [JSON Document Hashing] algorithm produces.

  `"https://w3id.org/json-ld-patch/v1"` identifies the context file
  [contexts/json-ld-patch-v1.jsonld at web-payments.org commit `2faef4cf`](https://github.com/web-payments/web-payments.org/blob/2faef4cfaada1f5dbcadb27440e637186074eaf2/contexts/json-ld-patch-v1.jsonld).
  Its SHA-256 digest, in hexadecimal, is
  `6816e2fc63a8a345e979508d0bf5e719a5694d0c59fac01c5c216cf3b36b5a5e`. This digest is informative:
  it lets an implementer check a built-in copy. It is RECOMMENDED that processors build this
  context in rather than dereference the URL, which redirects to a host that might not serve it.
- `patch`: A single JSON Patch {{#cite RFC6902}} document, i.e., one flat array of JSON Patch
  operation objects, that defines a set of transformations to be applied to a DID document. The
  result of applying the patch MUST be a conformant DID document according to the DID core v1.1
  specification {{#cite DID-CORE}}.
- `targetVersionId`: The version of the DID document that results from applying the patch, i.e., the
  `versionId` that will be returned in the [DID document metadata (data structure)] for the updated DID 
  document. The `targetVersionId` MUST be one more than the integer form of the `versionId` of the DID 
  document being updated. `versionId` is never a property of the DID document itself, so this requirement 
  cannot be checked when the update is constructed; it is enforced at resolution time.
- `sourceHash`: SHA-256 hash of the DID document that the patch MUST be applied to. The hash MUST be produced by the [JSON Document Hashing] algorithm.
- `targetHash`: SHA-256 hash of the DID document that results from applying the patch to the source document. The hash MUST be produced by the [JSON Document Hashing] algorithm.

{% set hide_text = `` %}
{% set ex_btcr2_unsigned_update =
`
~~~json
{{#include example-data/btcr2-unsigned-update.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="btcr2-unsigned-update-example",
  example=ex_btcr2_unsigned_update,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## BTCR2 Signed Update { #btcr2-signed-update }

A [BTCR2 Signed Update] is a Map data structure with the same properties as
[BTCR2 Unsigned Update (data structure)] and one additional property:

- `proof`: A [Data Integrity Proof (data structure)].

{% set hide_text = `` %}
{% set ex_btcr2_signed_update =
`
~~~json
{{#include example-data/btcr2-signed-update.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="btcr2-signed-update-example",
  example=ex_btcr2_signed_update,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## Data Integrity Config { #data-integrity-config }

A Data Integrity {{#cite VC-DATA-INTEGRITY}} proof with the `proofPurpose` set to `"capabilityInvocation"` and `proofValue` omitted.

The following properties MUST be included in the Data Integrity Config:

- `@context`: A context array. It MUST contain the same context URLs, in the same order, as the
  [BTCR2 Unsigned Update (data structure)] `@context` array.
- `type`: The string `"DataIntegrityProof"`.
- `cryptosuite`: The string `"bip340-jcs-2025"`.
- `verificationMethod`: A valid `verificationMethod` reference that exists in the most recent DID document.
- `proofPurpose`: The string `"capabilityInvocation"`.
- `capability`: A URN of the following format: `urn:zcap:root:${encodeURIComponent(did)}`. The `encodeURIComponent()` function is defined by ECMA-262 {{#cite ECMA-262}}.
- `capabilityAction`: A string declaring the action required for the capability invocation. The
  string MUST be set to `"Write"`.
- `invocationTarget`: MUST be the `did`.

{% set hide_text = `` %}
{% set ex_di_config =
`
~~~json
{{#include example-data/data-integrity-config.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="data-integrity-config-example",
  example=ex_di_config,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}

## Data Integrity Proof { #data-integrity-proof }

A [Data Integrity Proof] with the `proofPurpose` set to `"capabilityInvocation"`. This proof MUST be a valid invocation of the capability to update a **did:btcr2** DID document.

This data structure is a Map data structure with the same properties as [Data Integrity Config (data structure)] and one additional property:

- `proofValue`: MUST be a detached Schnorr signature produced according to Schnorr Signatures for secp256k1 {{#cite BIP340}}, as a Multibase `"base-58-btc"` {{#cite CONTROLLED-IDENTIFIERS}} encoded string.

{% set hide_text = `` %}
{% set ex_di_proof =
`
~~~json
{{#include example-data/data-integrity-proof.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="data-integrity-proof-example",
  example=ex_di_proof,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## Sidecar Data { #sidecar-data }

The [Sidecar Data] contains optional properties:

- `@context`: The context string `"https://btcr2.dev/context/v1"` ([BTCR2 Context])
- `genesisDocument`: OPTIONAL [Genesis Document]. It is REQUIRED when resolving **did:btcr2**
  identifiers with `x` HRP.
- `updates`: OPTIONAL array of [BTCR2 Signed Updates][BTCR2 Signed Update]. It is REQUIRED
  if the DID being resolved has ever had a published [BTCR2 Update].
- `casUpdates`: OPTIONAL array of [CAS Announcements][CAS Announcement (data structure)]. It is REQUIRED
  if the DID being resolved has used a [CAS Beacon] to publish a [BTCR2 Update].
- `smtProofs`: OPTIONAL array of [SMT Proofs][SMT Proof (data structure)]. It MUST contain one [SMT Proof (data structure)] for each [Beacon Signal] of an [SMT Beacon] that [Find Beacon Signals](operations/resolve.md#find-beacon-signals) finds. The DID controller keeps each [SMT Proof (data structure)] for the life of the DID.

{% set hide_text = `` %}
{% set ex_sidecar_data =
`
~~~json
{{#include example-data/sidecar-data.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="sidecar-data-example",
  example=ex_sidecar_data,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## SMT Proof { #smt-proof }

An [SMT Proof] data structure contains the following properties:

SHA-256 hashes {{#cite SHA256}} (`id`, `updateId`, `hashes`) MUST be `"base64url"` {{#cite RFC4648}} encoded without padding.

- `id`: SHA-256 hash of the root node.
- `nonce`: OPTIONAL 256-bit nonce, one for each index in each [Beacon Signal]. MUST be encoded as a string using `"base64url"` {{#cite RFC4648}} encoding without padding. If the DID controller does not have the `nonce`, the [SMT Proof] of that [Beacon Signal] cannot be verified.
- `updateId`: The OPTIONAL [BTCR2 Signed Update (data structure)] hashed with the [JSON Document Hashing] algorithm.
- `collapsed`: 256-bit bitmap with one bit for each level of the path from the leaf to the root. A `1` bit identifies a level at which the sibling is an empty subtree. The bit MUST be `1` at each of those levels. [Appendix: Optimized Sparse Merkle Tree Implementation] gives the value of an empty subtree. Bit `255` is the leaf level and bit `0` is the root level. Bit `i` is `bitAt(i)` of the decoded value as specified in the [SMT Proof Verification] algorithm. MUST be 32 bytes `"base64url"` {{#cite RFC4648}} encoded without padding. The number of entries in `hashes` plus the number of `1` bits in `collapsed` MUST be `256`.
- `hashes`: Array of the SHA-256 hashes of the non-empty sibling nodes on the path from the leaf to the root. Each hash MUST be `"base64url"` {{#cite RFC4648}} encoded without padding.


{% set hide_text = `` %}
{% set ex_sidecar_smt_proof =
'
An update in nonce mode (`nonce` and `updateId`):

~~~json
{{#include example-data/sidecar-smt-proof.json}}
~~~

No update in no-nonce mode (no `nonce` and no `updateId`, the index is empty):

~~~json
{{#include example-data/sidecar-smt-proof-empty.json}}
~~~
' %}

{{ ui::show_example_tabs(
  group_id="sidecar-smt-proof-example",
  example=ex_sidecar_smt_proof,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## Resolution Options { #resolution-options }

This data structure is defined by DID Resolution v1 {{#cite DID-RESOLUTION}}.

Resolution options MAY contain the following properties:

- `versionId`: OPTIONAL ASCII string representation of the specific version of a DID document to be resolved. It MUST be one or more ASCII digits that do not start with `0`, with a value of at most 2^53 - 1.
- `versionTime`: OPTIONAL XML Datetime normalized to UTC without sub-second decimal precision. It MUST have the form `YYYY-MM-DDThh:mm:ssZ`, with a four-digit year and `hh` at most `23`. The DID document to be resolved is the most recent version of the DID document that was valid for the DID at or before the specified `versionTime`.
- `minConf`: OPTIONAL positive integer (minimum `1`). It MUST be either a string that follows the rule for `versionId`, or a JSON number from 1 to 2^53 - 1 with an integer value, such as `6` or `6.0`. The minimum number of Bitcoin block confirmations required on a [Beacon Signal] transaction during resolution. Defaults to `6`.
- `sidecar`: [Sidecar Data (data structure)]. It MUST be a JSON object with no `null` members, and its `updates`, `casUpdates` and `smtProofs` members, when present, MUST be arrays. Resolve checks the rest of its contents only where it uses them.

{% set hide_text = `` %}
{% set ex_resolution_options =
`
~~~json
{{#include example-data/resolution-options.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="resolution-options-example",
  example=ex_resolution_options,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## DID Resolution Metadata { #did-resolution-metadata }

This data structure is defined by DID Resolution v1 {{#cite DID-RESOLUTION}}.

Resolution metadata MAY contain the following properties:

- `contentType`: OPTIONAL media type of the returned DID document. E.g., `"application/did"`.
- `error`: REQUIRED if an error occurs during DID resolution.

A **did:btcr2** resolver returning a bare DID document MUST use the media type `"application/did"` {{#cite DID-CORE}}. A resolver returning a full DID resolution result MUST use the media type `"application/did-resolution"` {{#cite DID-RESOLUTION}}. In both cases the `contentType` property records the media type of the DID document itself.

{% set hide_text = `` %}
{% set ex_did_resolution_metadata =
`
~~~json
{{#include example-data/did-resolution-metadata.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="did-resolution-metadata-example",
  example=ex_did_resolution_metadata,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## DID Document Metadata { #did-document-metadata }

This data structure is defined by DID Resolution v1 {{#cite DID-RESOLUTION}}.

Document metadata contains the following properties:

- `confirmations`: REQUIRED integer number of confirmations for the Bitcoin block that contains the most recently applied unique update for the resolved DID document. `0` when no [BTCR2 Update] has been applied.
- `deactivated`: REQUIRED boolean that represents whether the resolved DID document has been deactivated.
- `updated`: OPTIONAL `mediantime` of the Bitcoin block that contains the [Beacon Signal] of the last applied [BTCR2 Update] in XML Datetime format normalized to UTC without sub-second decimal precision.
- `versionId`: REQUIRED ASCII string representation of the version of the last Update operation for the resolved DID document. `"1"` when no [BTCR2 Update] has been applied.

{% set hide_text = `` %}
{% set ex_did_document_metadata =
`
~~~json
{{#include example-data/did-document-metadata.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="did-document-metadata-example",
  example=ex_did_document_metadata,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## CAS Announcement { #cas-announcement }

A data structure that maps DIDs to [BTCR2 Signed Update] hashes. All [BTCR2 Signed Updates (data structure)][BTCR2 Signed Update (data structure)] MUST be hashed with the [JSON Document Hashing] algorithm. The concrete representation of this data structure will be published to a [CAS].

{% set hide_text = `` %}
{% set ex_cas_announcement_data =
`
~~~json
{{#include example-data/cas-announcement.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="cas-announcement-example",
  example=ex_cas_announcement_data,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}


## Root Capability { #root-capability }

A Root Capability is an Object Capability used to authorize updates to a DID document. Implementation MAY use ZCAP-LD for capability invocations {{#cite ZCAP-LD}}.

The Root Capability MUST be a map containing only the following properties:

- `@context`: MUST be the context string `"https://w3id.org/zcap/v1"`
- `id`: MUST be a URN of the following format: `urn:zcap:root:${encodeURIComponent(did)}`. The `encodeURIComponent()` function is defined by ECMA-262 {{#cite ECMA-262}}.
- `invocationTarget`: MUST be the `did`.
- `controller`: MUST be the `did`.

{% set hide_text = `` %}
{% set ex_root_capability =
`
~~~json
{{#include example-data/root-capability.json}}
~~~
` %}

{{ ui::show_example_tabs(
  group_id="root-capability-example",
  example=ex_root_capability,
  hide=hide_text,
  default="hide",
  show_label="Show Example",
  hide_label="Hide"
) }}
