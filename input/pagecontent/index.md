
This creates IG with binary examples using the [IG Publisher ig-loader BinaryAdjunctFile feature](https://build.fhir.org/ig/FHIR/ig-guidance/binaries.html).

<div markdown="1" class="dragon">

ig-loader does not fully work.
- some cases the given mime-type is not used
- other elements of attachment should be allowed (title, creation, etc)

</div>
<br clear="all">

### How to interpret the results

The results below were checked in the generated resource JSON with IG Publisher 3.0.1. Generating an HTML example page does **not** mean ig-loader successfully loaded its file.

- **PASS (attachment loaded):** the `ig-loader-...` marker in `Attachment.id` is removed and the file is embedded as base64 in `Attachment.data`.
- **PARTIAL PASS (attachment metadata):** additional attachment fields are preserved and the resource passes FHIR validation, but the file is not loaded: `Attachment.id` retains `ig-loader-...` and no file data is embedded. The metadata itself does not cause a FHIR validation error.
- **FHIR validation is separate:** a resource can pass FHIR validation (including with zero QA errors) while ig-loader fails to load its file. The results below distinguish those outcomes.
- **PASS (Binary loading):** the marker in `Binary.data` is replaced by base64 file data.
- **PASS (Binary contentType):** file data loads and the requested contentType is preserved, including when it differs from the type inferred from the file extension.
- **LINK ONLY:** an attachment URL points to a Binary or external resource; the attachment itself does not use ig-loader. A Binary link works here when its target Binary has loaded data.

### Binary examples:

- [Binary of a PNG](Binary-B-ink.html): **PASS**, embeds the ink signature with `image/png`
- [Binary of TEXT](Binary-B-hello-world.html): **PASS**, embeds the hello world text with `text/plain`
- [Binary of JSON](Binary-J-hello-world.html): **PASS**, embeds the JSON file with `application/json`
- [Binary of XML](Binary-x-hello-world.html): **PASS**, embeds the XML file with `application/xml`
- [Binary of PDF](Binary-p-hello-world.html): **PASS**, embeds the PDF file with `application/pdf`
- [Binary of CQL](Binary-C-hello-world.html): **PASS**, embeds the FHIR R4 CQL source with `text/cql`
- Binary preserves the specified contentType, even when it differs from the type inferred from the file extension:
  - [Binary of a TEXT MARKDOWN with contentType specified](Binary-B-hello-world-markdown.html): **PASS**, data loads with `text/markdown`
  - [Binary of a XML with fhir contentType specified](Binary-x-hello-world-mime.html): **PASS**, data loads with `application/fhir+xml`
  - [Binary of a JSON with fhir contentType specified](Binary-J-hello-world-mime.html): **PASS**, data loads with `application/fhir+json`

### DocumentReference examples:

- [DocumentReference of TEXT without contentType](DocumentReference-Dr-hello-world-no-contentType.html): **PASS**, loader ID is removed and file data is embedded; contentType is inferred as `text/plain`
- [DocumentReference of TEXT with contentType](DocumentReference-Dr-hello-world.html): **PASS**, loader ID is removed and file data is embedded as `text/plain`
- [DocumentReference of CQL without contentType](DocumentReference-Dr-hello-world-cql-no-contentType.html): **PASS**, loader ID is removed and file data is embedded; contentType is inferred as `text/cql`
- [DocumentReference of CQL with contentType](DocumentReference-Dr-hello-world-cql.html): **PASS**, loader ID is removed and file data is embedded as `text/cql`
- [DocumentReference linking to a CQL Binary](DocumentReference-Dr-hello-world-cql-binary.html): **PASS as a link**, uses an attachment URL with `text/cql`; the target Binary contains the file data
- These DocumentReference attachments load when only contentType is populated:
  - [Another DocumentReference of TEXT with contentType](DocumentReference-Dr-hello-world-mime.html): **PASS**, loader ID is removed and file data is embedded as `text/plain`
  - [DocumentReference of a markdown txt file](DocumentReference-Dr-hello-world-markdown.html): **PASS**, loader ID is removed and file data is embedded as `text/markdown`
  - [DocumentReference with most attachment metadata](DocumentReference-Dr-hello-world-most.html): **PARTIAL PASS**, the extra metadata is preserved and the resource passes FHIR validation, but the loader ID remains and no file data is embedded. The metadata does not cause a FHIR validation error.
  - [DocumentReference with full attachment metadata](DocumentReference-Dr-hello-world-all.html): **PARTIAL PASS**, the extra metadata is preserved and the resource passes FHIR validation, but the loader ID remains and no file data is embedded. The metadata does not cause a FHIR validation error.

- [DocumentReference with many content attachments both data and Binary](DocumentReference-all-contents.html): **MIXED**, all six file-loaded attachments (TEXT, PNG, JSON, XML, PDF, CQL) have their loader IDs removed and file data embedded. All six Binary URL links point to populated Binary resources; those links do not use attachment ig-loader processing.

The CQL examples use the same `hello-world.cql` source library with `using FHIR version '4.0.1'` and a simple greeting expression in Patient context. The [Hello World Library](Library-HelloWorld.html) **successfully loads** the CQL source: its attachment loader ID is removed, CQL data is embedded, and translated ELM XML is generated. The Binary and DocumentReference patterns demonstrate CQL source (`text/cql`), not translated ELM JSON or XML. The multi-attachment example includes CQL both as an ig-loader attachment and as a link to a Binary.

### Profiling DocumentReference

**The intended test is whether a profile can require contentType while using ig-loader. The profiled example successfully loads its attachment, but this profile does not currently require contentType; the proposed constraint remains commented out.**
- [DocumentReferenceFoo profile](StructureDefinition-DocumentReferenceFoo.html): fixes status to `current`; the proposed requirement for attachment contentType is commented out, so contentType is not currently required by this profile
- [Profiled DocumentReference](DocumentReference-Dr-Ink-profiled.html): **PASS**, loader ID is removed and PNG data is embedded as `image/png`

### Media example

Note that Media is removed from FHIR in R5. So it only exists in R4. Thus recommendation is to use DocumentReference in R4.

- [MediaFoo profile](StructureDefinition-MediaFoo.html): fixes status to `completed`; does not require contentType
- [Media example](Media-Media-hello-world.html): **LINK ONLY**, uses an external URL, not ig-loader. The title `Hello World PDF Link` is preserved; the specified `text/plain` does not match the URL's `.pdf` extension.
- [Media using ig-loader](Media-Media-Ink-profiled.html): **PASS**, loader ID is removed and PNG data is embedded as `image/png`

### Document Bundle and its inline resources

These inline instances are embedded as Bundle entries, not published as standalone example pages. Their links below open the Bundle JSON, where each resource can be inspected by its ID.

- [Document Bundle](Bundle-hello-bundle.html): contains a Composition, DocumentReference, and Patient. **LINK ONLY**, the attachment uses an external URL, not ig-loader. The Publisher reports an informational warning about that URL not being included in the document Bundle; this is separate from attachment loading failure.
- [ad-composition-123 (Composition entry)](Bundle-hello-bundle.json): the first entry describes the advance directive, references the patient, and includes a section pointing to the DocumentReference. The Composition title is `Advance Directive Document` and the section title is `Advance Directive`.
- [advance-directive-123 (DocumentReference entry)](Bundle-hello-bundle.json): links to the external PDF; the supplied attachment title `Advance Directive Document` is preserved.
- [ad-patient-123 (Patient entry)](Bundle-hello-bundle.json): John Doe, the subject shared by the Composition and DocumentReference.

### Explicit data, contained resources, and Provenance

These examples test explicit base64 data and resource references, not ig-loader. The presence of embedded data here therefore does not demonstrate successful file loading. Inline instances have no standalone page; their links open the containing resource's JSON. Broken generated narrative links are noted separately from the resource reference and attachment data results.

- [ExampleData (standalone DocumentReference)](DocumentReference-ExampleData.html): contains explicitly supplied base64 data for `Hello world!` with contentType `text/markdown`; no loader marker is used.
- [InlineData (contained DocumentReference)](Provenance-ProvenanceWithInlineData.json): contains the same explicitly supplied markdown data. It is embedded in both ProvenanceWithInlineData and ObservationWithInlineData, rather than published independently.
- [LinkToData (contained DocumentReference)](Provenance-ProvenanceWithInlineDataLink.json): **LINK ONLY**, points to an external markdown URL with `text/markdown`; no file data is embedded.
- [ProvenanceWithInlineData](Provenance-ProvenanceWithInlineData.html): contains InlineData and targets it using `#InlineData`; its author points to Practitioner/123. The resource contains the attachment data, but QA reports a broken generated narrative hyperlink to the contained DocumentReference.
- [ProvenanceWithExampleData](Provenance-ProvenanceWithExampleData.html): targets the standalone DocumentReference/ExampleData and records Practitioner/123 as author; the DocumentReference is referenced, not contained.
- [ProvenanceWithInlineDataLink](Provenance-ProvenanceWithInlineDataLink.html): contains LinkToData and targets it using `#LinkToData`; its author points to Practitioner/123. QA reports a broken generated narrative hyperlink to the contained DocumentReference; the external attachment URL is preserved.
- [ObservationWithInlineData](Observation-ObservationWithInlineData.html): a final hemoglobin observation of 13.5 g/dL for Patient/456; contains InlineData and references it through `derivedFrom`. QA recommends adding a performer and an effective time; those recommendations are unrelated to attachment loading.
- [ProvenanceWithInlinePractitioner](Provenance-ProvenanceWithInlinePractitioner.html): targets Observation/ObservationWithInlineData and contains its author Practitioner, referenced as `#123`. QA reports a broken generated narrative hyperlink to the contained Practitioner.

### Supporting patient and practitioner

- [Patient456 (published as Patient/456)](Patient-456.html): Jane Smith, the subject of ObservationWithInlineData; no attachment or ig-loader test.
- [Practitioner-123 (published as Practitioner/123)](Practitioner-123.html): John Doe, the author referenced by the Provenance examples; no attachment or ig-loader test. The same instance is also [contained in ProvenanceWithInlinePractitioner](Provenance-ProvenanceWithInlinePractitioner.json), where its local reference is `#123`.

### References:

- [Documentation on BinaryAdjunctFile](https://build.fhir.org/ig/FHIR/ig-guidance/binaries.html)
- [GitHub repo](https://github.com/JohnMoehrke/testBinary)
- [ig publisher is not handling DocumentReference right](https://chat.fhir.org/#narrow/channel/179252-IG-creation/topic/DocumentReference.20ig-loader.20is.20broken/with/634072838)
  - [Fix adjunct artifact content type handling](https://github.com/HL7/fhir-ig-publisher/pull/1420) -- MERGED
- [ig publisher still fails](https://chat.fhir.org/#narrow/stream/215610-shorthand/topic/ig-loader.20examples) -- CLOSED
  - [ig publisher issue](https://github.com/HL7/fhir-ig-publisher/issues/355) -- CLOSED
- [chat thread](https://chat.fhir.org/#narrow/stream/179252-IG-creation/topic/binary.20resources)
- [sushi chat thread](https://chat.fhir.org/#narrow/stream/215610-shorthand/topic/.22Big.20data.22)
- [sushi binary adjunct chat thread](https://chat.fhir.org/#narrow/stream/215610-shorthand/topic/Binary.20Adjunct)
  - with resolved [sushi bug](https://github.com/FHIR/sushi/issues/1005)
- [DocumentReference contentType can not be populated](https://github.com/HL7/fhir-ig-publisher/issues/1257) -- FIXED by merged [PR #1420](https://github.com/HL7/fhir-ig-publisher/pull/1420); the issue itself remains open upstream.
- [ig-loader does not allow any attachment elements](https://github.com/HL7/fhir-ig-publisher/issues/1272) -- OPEN. [Dr-hello-world-most](DocumentReference-Dr-hello-world-most.html) and [Dr-hello-world-all](DocumentReference-Dr-hello-world-all.html) are partial passes: the extra attachment metadata is preserved without causing FHIR validation errors, but the file itself is not loaded. These examples do not isolate which metadata element is associated with the loading failure.
