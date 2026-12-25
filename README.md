# JqAssignReceipt

[配布ZIPをダウンロード](./JqAssignReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review a jq assignment migration without silently losing, duplicating or
changing JSON records.**

A data export changes plain assignment (.a = .b) into update assignment
(.a |= .b). The latter reads .b inside the existing .a, rather than from
the whole original document. More subtly, if the RHS produces several values,
plain assignment emits several entire JSON documents while update assignment
uses the first value. If there are no values, plain assignment emits no
document and update assignment deletes the target. A later transformation can
make two final outputs appear identical while an intermediate stream differed.

JqAssignReceipt compares two finite declarative assignment pipelines on
explicit synthetic JSON records. Restore every intermediate stream of selected
records to old behavior, preserve every intermediate stream of the others from
the candidate, and search only authorized candidate assignment modes. It
returns the fewest changed modes, an executable standalone jq filter, final
JSON Lines output and a reversible policy receipt, or holds when impossible.
Offline, free under MIT, standard-library Python. The application does not
execute jq itself or accept arbitrary jq scripts.

## Primary references and existing-tool difference

- [jq 1.7 manual, assignment](https://jqlang.org/manual/v1.7/#assignment):
  plain vs update assignment, RHS context, zero/multiple results, and
  simultaneous assignment to multiple paths.
- [jq 1.7 manual](https://jqlang.org/manual/v1.7/) for getpath, path, select,
  array iteration, truthiness and error handling.
- [jq 1.7 builtin.jq](https://github.com/jqlang/jq/blob/jq-1.7/src/builtin.jq),
  _assign and _modify: update uses the first RHS result and accumulates
  deletion paths for a final delpaths; this is important for deleting
  multiple indices in one array without prematurely shifting later targets.

jq itself is the authoritative transformer and primary independent oracle.
It does not take an old/candidate declarative pipeline, per-record mixed
preservation requirements, and a list of editable operations to compute a
minimal allowed mode repair and reversible byte-span receipt. This is a
contract-based workflow around jq's existing semantics, not a claim to
replace jq or invent its assignment behavior. No upstream code is bundled.

The third supported mode, keep-empty, is an explicit generated filtered LHS
around normal update assignment: ignore a target when its local RHS produces
zero results. It is not a new jq operator. A nonempty RHS whose first value
is null or false still assigns that value. In particular an absent object
field remains absent if skipped.

## Run

Python 3.10+ intended, Linux 3.12.16 and 3.13.5 verified. No Python dependencies
or jq executable needed for the planner. To run the generated filter, use jq
1.7 and the exact validated input.jsonl derived from documents.json.

    python jq_assign_receipt.py inspect examples/01-root-versus-local/old.policy
    python jq_assign_receipt.py plan examples/01-root-versus-local/old.policy examples/01-root-versus-local/candidate.policy examples/01-root-versus-local/documents.json examples/01-root-versus-local/contract.json review-out
    jq -cS -f review-out/repaired.jq examples/01-root-versus-local/input.jsonl
    python jq_assign_receipt.py undo review-out/repaired.policy review-out/receipt.json restored.policy

In example 01, selected release has input {"a":{"b":10},"b":20}; old plain
assignment yields {"a":20,"b":20}, candidate update yields {"a":10,"b":20}.
One permitted mode change restores the selected old stream while the
unselected same record (both b values 10) stays at candidate outputs.

Inspect shows exact input hash, ordered steps, paths and RHS definitions.
Render emits a standalone jq program from a supported policy:

    python jq_assign_receipt.py render examples/01-root-versus-local/candidate.policy candidate.jq

Render alone does not validate future input documents, and the generated jq
filter enforces only target parent/index validity, not all the application's
size/value constraints. Use prevalidated documents only; do not pipe secrets
or personal records into examples or tests.

Plan exit0/ready creates report.json, repaired.policy, repaired.jq,
output.jsonl and receipt.json in a new directory. Exit3/hold creates only
report.json. Exit2/refused covers invalid or out-of-profile inputs, mismatched
hashes, stream budget, existing output or input/output errors. Undo writes an
exclusive new file equal to the original **candidate policy**, not its old
historical counterpart. Program output is canonicalized, typed JSON Lines,
ordered by input document then jq stream order; report preserves boundaries
of each input record, including empty streams. Native jq output formatting
can differ (e.g. Unicode escaping), but its typed JSON values are compared
after canonicalization, not by raw native output bytes.

## Supported policy

The profile is "jq-1.7-explicit-disjoint-assignment-stream". Policy UTF-8,
LF-terminated, exact first line JQ-ASSIGN/1, optional blank and full-line #
comments. One step per tab-separated line: step, ID, mode, target path array
JSON, RHS object JSON. For example (literal tab separators):

    JQ-ASSIGN/1
    step	assign	plain	[["a"]]	{"kind":"project","path":["b"],"expand":"one","filter":"all"}

Modes:
- plain: RHS receives whole current document, emits one independently modified
  document per RHS value (all targets receive that value); no values = no document.
- update: RHS receives old value of each target independently, uses first result,
  and if none, defers target deletion until other non-overlapping targets have
  been considered. Multiple array deletions retain original path positions.
- keep-empty: same local first-result replacement, but skip targets with zero
  results without deleting or materializing an absent field.

Targets: 1–4 explicit, distinct, mutually non-overlapping (neither ancestor nor
descendant) paths per stage. Path elements are Unicode scalar strings max128
characters or integer indices 0..31. Each nonempty target path has at most five
elements. Intermediate target parents must exist with appropriate container
types and array indices must be in range at every reached stage. Missing
object *leaf* keys are permitted. No negative, computed, slicing, wildcard,
overlapping or root target paths. No insertion beyond existing array elements.

RHS exactly one of:
- {"kind":"literal","values":[...]}: zero to eight literal JSON stream values.
  An empty values list emits no result, while [null] emits one JSON null.
- {"kind":"project","path":[...],"expand":"one" or "array","filter":"all" or
  "not-null" or "truthy"}: read explicit path relative to current RHS input.
  Empty path denotes that input itself. Missing key or out-of-range index and
  traversal through null yield null; an incompatible non-null container yields
  empty (explicit safe getpath). Expand one retains a single read value;
  expand array emits elements only if actual array, otherwise none.
  Filter all retains all; not-null rejects null only; truthy rejects null and
  false only (0, empty string, empty array and empty object remain true).

The generated jq filter uses only generated path expressions, literal values,
safe projection and whitelisted assignments. No user-supplied executable
code, environment access, input functions, modules, regexes or arithmetic.

Old and candidate must have identical ordered step IDs (unique ASCII letter
first, letters/digits/_/- max40). Their paths, RHS and modes may differ.
Only the candidate modes of the authorized IDs can be repaired. Maximum eight
steps; five editable IDs (243 candidate mode vectors). Policies cannot change
other policy bytes, RHS or targets during repair.

## Input and preservation contract

documents.json exactly {"documents":[{"id":"release","value":{...}}, ...]}.
One to twelve unique IDs (same syntax as step IDs), each starting JSON object.
Supported values: valid Unicode scalar strings, null, booleans, integers in
the exact ±(2^53−1) range, arrays, objects with unique keys. Floats, duplicate
keys, invalid scalar surrogate code points and non-JSON constants are refused.
Each input/literal value up to depth8,256 nodes,32 array elements/object members,
strings/keys256 characters; path keys max128. Each intermediate stream per
input document max64 output documents and 16,384 JSON value nodes total. These
limits are enforced on old/candidate and every searched variant. A shape or
budget violation in old/candidate refuses the contract; a violating candidate
variant is excluded, not considered an approximate match.

Contract exactly six fields:

- profile: the profile above.
- old_sha256, candidate_sha256, documents_sha256: raw-byte SHA-256 digests.
- selected: nonempty unique array of document IDs whose old full prefix stream
  must be restored.
- editable: unique candidate step IDs (max5) whose modes may change.

Every nonselected document must preserve full candidate prefix streams.
Stage0 is the input singleton; stage k is the ordered stream after the first
k transformations of that original document. JSON equality ignores object
key order and whitespace but preserves array/stream order, multiplicity,
JSON types and values. Booleans and integers are not interchangeable.
There is no flattening of streams across input records during proof.
Report records exact old, candidate, and successful result prefix streams,
including empty lists and multiple emitted documents.

Policy max64KiB; documents/contract/receipt max256KiB; malformed, ambiguous
or excessive inputs refused. No approximate fallback.

## Selection and undo

Evaluate all authorized mode vectors; choose one matching the full mixed
contract with fewest edited step modes; lexicographic sorted (step ID,new mode)
pairs break ties. This is exhaustive in the bounded supported model only.
Mode spans alone are replaced; all other candidate bytes including UTF-8
comments, JSON formatting, step order and targets are kept. Receipt contains
result, candidate and contract hashes and each changed mode's original/result
values. Undo verifies result hash, replaces mode fields and checks restored
candidate hash. SHA-256 provides integrity checks, not a signature or
authorization.

## Reproduce

32 synthetic examples indexed in examples/INDEX.json (24 ready,8 hold).
Old and candidate policies, source documents, exact contract, actual generated
jq programs, native prefix results, CLI report and successful output/undo.
Examples cover root/local reads, multiple outputs, empty vs null, skip vs
delete, deferred array deletion and nested siblings, truthiness, non-null
false retention, missing leaves, quote/Unicode keys, prefix-only drift,
shared-document veto, invalid intermediate targets, and bool/int distinction.

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/external_cli.py

Tests require preinstalled jq 1.7. Independent oracle compiles explicit
getpath LHSs and bracket RHSs (the application emits bracket LHSs and safe
getpath RHSs), evaluates each prefix directly in native jq, independently
searches subsets of changed modes, and separately consumes the actual
generated jq programs. Native inputs and scripts are self-authored synthetic
fixtures; no actual business systems or files are used.

verification/ results:

- 172 contracts,396 input records,1136 candidate mode states,1552 native
  policy queries,1337 prefix streams. 72 ready/100 hold,13 collateral vetoes,
  3 out-of-profile variants excluded,41 no-op,42 selected record streams
  restored,35 protected nonselected records/100 prefix streams,72 exact
  inverses. Among selected records with drift,37 had equal final output but
  different intermediate streams.
- Additional 5577 scalar/assignment cases,495 native prefix queries and
  495 actual generated jq script matches.
- 173 actual application CLI calls: 32 policy,20 document,20 contract,4
  runtime-boundary,11 receipt refusals;3 exclusive-output checks;20 each
  inspect, render and inverse.
- 32 actual plans,24 ready/8 hold,88 actual generated jq programs and
  native prefix queries,295 prefix streams and105 final emitted documents
  verified,24 actual CLI inverses.

Both Python 3.12.16 and 3.13.5 reproduce reports and examples. To regenerate
examples, run tests/fixtures.py in a fresh copy without an existing examples
directory.

## Limits

Finite synthetic assignment migration review only. No arbitrary jq interpreter,
general path analysis, arbitrary JSON numbers, multi-root stream inputs,
variables, dynamic selectors, built-in libraries, I/O, arithmetic, or
cross-record transformations. The supported output proof uses typed ordered
streams and canonical object keys, not JSON source byte preservation or
native output formatting. The reversible item is the candidate policy.
Other jq versions/platforms, maximum workload performance, business adoption
and demand are unverified. Finite tested records do not guarantee future
records or production rollout safety.
