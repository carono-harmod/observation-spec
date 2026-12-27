# Harmod Observation Specification

Version: 0.1.0 (experimental). This optional, language-neutral observation contract describes an application composition and observed execution, independently from the core protocol, transport and package manager.

## Snapshot

A producer MAY expose a UTF-8 JSON snapshot named `harmod-observation.json`. The [schema](observation.schema.json) defines its envelope. The producer MUST derive topology from the actual configured composition, not application-specific guesses. Node IDs and link IDs MUST be unique within a snapshot; every link and step MUST reference an existing node or link. A data-flow link represents configured transfer of data, not a direct module invocation. A dependency link describes a declared relationship, not evidence that a call occurred.

A run is null before execution. Each run has an independent identity, a status and an ordered list of actual observed steps. Sequence numbers MUST be strictly increasing within the run. `start`, `result` and `error` describe operation events; `input` and `output` describe application boundaries. A supplied link MUST identify the observed transfer, and its destination MUST match the step node. A result MUST not be fabricated from a planned edge. Invocation identity and caller are preserved when available. Payload is an unmodified JSON value captured at the indicated event. Redacted or omitted payload policy is outside this initial profile; a producer MUST NOT publish secrets or sensitive values to unauthorized viewers.

A producer MAY publish successive snapshots of the same run or replace a completed run with another. File publication SHOULD use atomic replacement. A consumer MUST reject unsupported protocol versions and dangling or duplicate identifiers, MUST NOT execute code from the source, and MUST distinguish replay of completed events from live execution control. No observer is required for an application to run. This specification does not grant filesystem, network, execution or module access. Distribution, discovery, storage and transport are independent choices.

## Conformance

Use the JSON schema and the semantic cases in `conformance.json`. A consumer may render any conformant producer without recognizing its programming language, module names, source repository or package manager. A second unrelated producer with different IDs is a required compatibility case.
