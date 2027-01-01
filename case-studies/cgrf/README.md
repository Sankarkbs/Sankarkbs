# Request submission and correction

**Synthetic portfolio demonstration** · This fictional public service workflow illustrates functional analysis. It does not describe BESCOM procedures, actual screens or live system behavior.

## Business process diagram

![A draft passes through a completeness check. Missing details return it for correction. A complete request receives a reference.](../../assets/diagrams/request.svg)

A requester submits a draft. Missing details send the requester back to edit the same draft. A complete submission receives a reference.

## Functional requirements document

**Objective** — Let a requester correct missing information without retyping valid entries or generating duplicate references.

| ID | Proposed system behavior |
| --- | --- |
| FR-01 | Require a category and a description containing at least one non-space character. |
| FR-02 | On an incomplete submission, preserve all entries, flag each missing field and keep the draft editable. |
| FR-03 | On the first valid submission, save the request and issue a unique reference. |
| FR-04 | If the same submitted draft is sent again, display the existing reference without creating another request. |

**Decision to confirm** — Can a requester edit a submitted request? This example ends at reference issuance and leaves subsequent changes out of scope.

[Return to portfolio](../../README.md)
