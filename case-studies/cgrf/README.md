# CGRF Web Application

The CGRF Web Application supports electricity consumer grievance redressal across five Karnataka Electricity Supply Companies (ESCOMs).

## Organizations and project coverage

The locations below describe the project scope and may cover only part of each organization’s service area.

- **BESCOM** — Bangalore Electricity Supply Company Limited<br>
  Bengaluru, Kolar, Tumakuru, Chitradurga and Davanagere.
- **MESCOM** — Mangalore Electricity Supply Company Limited<br>
  Dakshina Kannada, Udupi, Chikkamagaluru and Shivamogga.
- **HESCOM** — Hubli Electricity Supply Company Limited<br>
  Dharwad, Belagavi and Uttara Kannada.
- **GESCOM** — Gulbarga Electricity Supply Company Limited<br>
  Kalaburagi, Ballari, Bidar and Raichur.
- **CESC** — Chamundeshwari Electricity Supply Corporation<br>
  Mysuru, Mandya, Hassan and Kodagu.

## My Business Analyst responsibilities

I analyzed business requirements, examined application workflows and helped define functional requirements. I also prepared user manuals with instructions for using the application.

---

## Synthetic portfolio demonstration

**Request submission and correction** is a fictional example of functional analysis. The diagram and requirements below illustrate a sample workflow. They do not describe any ESCOM’s procedures, actual screens or production behavior.

### Business process diagram

![A draft passes through a completeness check. Missing details return it for correction. A complete request receives a reference.](../../assets/diagrams/request.svg)

A requester submits a draft. Missing details send the requester back to edit the same draft. A complete submission receives a reference.

### Functional requirements document

**Objective** — Let a requester correct missing information without retyping valid entries or generating duplicate references.

| ID | Proposed system behavior |
| --- | --- |
| FR-01 | Require a category and a description containing at least one non-space character. |
| FR-02 | On an incomplete submission, preserve all entries, flag each missing field and keep the draft editable. |
| FR-03 | On the first valid submission, save the request and issue a unique reference. |
| FR-04 | If the same submitted draft is sent again, display the existing reference without creating another request. |

**Decision to confirm** — Can a requester edit a submitted request? This example ends at reference issuance and leaves subsequent changes out of scope.

[Return to portfolio](../../README.md)
