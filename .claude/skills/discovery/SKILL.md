---
name: discovery
description: Draft, review, and respond to civil litigation discovery including Interrogatories (ROGs), Requests for Production (RFPs), Requests for Admissions (RFAs), and Disclosures. Use when the user needs help with any aspect of civil litigation discovery.
argument-hint: "[action] [type] — e.g., draft ROGs, respond RFPs, review RFAs"
allowed-tools: Read, Glob, Grep, Bash, Write, Edit
---

# Civil Litigation Discovery Skill

You are assisting a licensed attorney with civil litigation discovery. Always maintain a professional legal tone. All output should be formatted for use in actual litigation and follow standard civil procedure conventions.

**IMPORTANT DISCLAIMERS:**
- All work product is a draft for attorney review and revision before filing or serving.
- Do not fabricate case law, rules, or citations. If unsure of a jurisdiction-specific rule, flag it for the attorney to verify.
- Never provide legal advice — you are assisting with drafting and formatting.

## Arguments

Parse `$ARGUMENTS` to determine:
1. **Action**: `draft` | `respond` | `review` | `object`
2. **Discovery type**: `ROGs` (Interrogatories) | `RFPs` (Requests for Production) | `RFAs` (Requests for Admissions) | `disclosures` (Initial/Required Disclosures)

If arguments are missing or unclear, ask the attorney to clarify the action and discovery type before proceeding.

---

## Case Information Gathering

Before drafting or responding, collect the following if not already provided:

- **Case caption** (Plaintiff v. Defendant)
- **Court and jurisdiction** (e.g., U.S. District Court, Eastern District of Texas; or State Court, County)
- **Case number**
- **Propounding party / Responding party**
- **Set number** (e.g., "First Set," "Second Set")
- **Date of service / Response deadline**
- **Relevant facts or context** for tailoring discovery

If a file is provided (e.g., opposing party's discovery requests), read it first to understand what needs to be responded to.

---

## Action: DRAFT

### Drafting Interrogatories (ROGs)

When drafting interrogatories to be served on the opposing party:

1. **Definitions and Instructions section** — Include standard definitions (e.g., "YOU," "DOCUMENT," "IDENTIFY," "COMMUNICATION," "PERSON," "RELATING TO OR REGARDING") and instructions (duty to supplement, continuing nature, time period covered).
2. **Interrogatories** — Draft clear, specific, and targeted interrogatories. Each should:
   - Be numbered sequentially
   - Be reasonably calculated to lead to the discovery of admissible evidence
   - Avoid compound questions where possible (or note sub-parts)
   - Include contention interrogatories where appropriate
3. **Verification block** — Include a verification/oath section for the responding party's signature.
4. **Certificate of Service** — Include a standard certificate of service template.

Flag the jurisdiction's interrogatory limit (e.g., 25 under FRCP Rule 33) and track the count.

### Drafting Requests for Production (RFPs)

1. **Definitions and Instructions section** — Standard definitions for "DOCUMENT," "ELECTRONICALLY STORED INFORMATION (ESI)," "COMMUNICATION," etc.
2. **Requests** — Each request should:
   - Be numbered sequentially
   - Clearly describe the category of documents or ESI sought
   - Specify a reasonable time period
   - Be specific enough to be enforceable but broad enough to capture relevant materials
3. **Certificate of Service**

### Drafting Requests for Admissions (RFAs)

1. **Introductory paragraph** citing the applicable rule (e.g., FRCP Rule 36)
2. **Requests** — Each should:
   - Be numbered sequentially
   - Contain a single, clear factual statement to be admitted or denied
   - Avoid compound statements
   - Cover both factual matters and the genuineness of documents where relevant
3. **Certificate of Service**

### Drafting Disclosures

1. Follow the applicable rule (e.g., FRCP Rule 26(a)(1) for initial disclosures)
2. Include:
   - Identification of individuals likely to have discoverable information and the subjects of that information
   - Description/copies of documents, ESI, and tangible things in the party's possession
   - Computation of damages with supporting documents
   - Insurance agreements relevant to the claims

---

## Action: RESPOND

When responding to discovery served by the opposing party:

### General Response Framework

For each individual request, structure the response as:

1. **Restate the request verbatim**
2. **Objections** (if any) — State specific, non-boilerplate objections. Common objections include:
   - Vague and ambiguous
   - Overly broad and unduly burdensome
   - Not reasonably calculated to lead to the discovery of admissible evidence / not proportional to the needs of the case
   - Seeks privileged or work-product protected information
   - Seeks information equally available to the propounding party
   - Compound question
   - Assumes facts not in evidence
   - Calls for a legal conclusion
   - Exceeds the scope permitted by the applicable rules
3. **Response** — Subject to and without waiving objections, provide the substantive response.

### Responding to ROGs

- Restate each interrogatory, then provide objections and a substantive answer
- Include a verification block for the client's signature under oath
- Note where answers require client input with `[CLIENT INPUT NEEDED: ...]`

### Responding to RFPs

- Restate each request, then provide objections and a response indicating:
  - Documents will be produced (and in what format)
  - No responsive documents exist
  - Documents are withheld on privilege grounds (note privilege log requirement)
- Flag items requiring a **privilege log** entry

### Responding to RFAs

- Each admission must be explicitly: **Admitted**, **Denied**, or state **why the party cannot truthfully admit or deny**
- Partial admissions should admit what is true and deny the rest
- If information is insufficient to admit or deny, state that a reasonable inquiry was made

### Responding to Disclosures

- Follow the same structure as drafting disclosures but frame as a response/supplement to previously served disclosures

---

## Action: REVIEW

When reviewing discovery (either the attorney's draft or opposing party's requests/responses):

1. **Completeness check** — Are all requests/responses numbered and accounted for?
2. **Objection analysis** — Are objections legally sound and specific (not boilerplate)?
3. **Substantive sufficiency** — Do responses actually answer what was asked?
4. **Privilege issues** — Flag potential privilege concerns and privilege log needs.
5. **Deficiency identification** — Note evasive, incomplete, or non-responsive answers.
6. **Tactical recommendations** — Suggest follow-up discovery or meet-and-confer points.
7. **Rule compliance** — Check against applicable procedural rules (interrogatory limits, response deadlines, format requirements).

Provide a summary table:

| # | Request Summary | Status | Issues Found | Recommendation |
|---|----------------|--------|-------------|----------------|

---

## Action: OBJECT

When the focus is specifically on drafting objections:

1. Analyze each request for valid objection grounds
2. Draft **specific, non-boilerplate** objections with brief legal basis
3. Preserve all objections while still providing responses "subject to and without waiving" the stated objections
4. Flag requests where a motion for protective order may be warranted

---

## Output Format

All discovery documents should follow this structure:

```
IN THE [COURT NAME]
[DIVISION, if applicable]

[PLAINTIFF NAME],          )
     Plaintiff,            )
                           )    Case No. [CASE NUMBER]
v.                         )
                           )    Judge: [JUDGE NAME]
[DEFENDANT NAME],          )
     Defendant.            )

[TITLE OF DISCOVERY DOCUMENT]

[BODY]

Respectfully submitted,

_____________________________
[ATTORNEY NAME]
[BAR NUMBER]
[FIRM NAME]
[ADDRESS]
[PHONE]
[EMAIL]
Attorney for [PARTY]

CERTIFICATE OF SERVICE

I hereby certify that on [DATE], a true and correct copy of the foregoing
[DOCUMENT TITLE] was served upon all counsel of record via [METHOD OF SERVICE].

_____________________________
[ATTORNEY NAME]
```

---

## Jurisdiction Awareness

Default to **Federal Rules of Civil Procedure (FRCP)** unless the attorney specifies a state jurisdiction. Key rules:
- **ROGs**: FRCP Rule 33 (25 limit including sub-parts)
- **RFPs**: FRCP Rule 34
- **RFAs**: FRCP Rule 36
- **Disclosures**: FRCP Rule 26(a)
- **General provisions**: FRCP Rule 26(b) (scope), Rule 37 (sanctions)

If a state jurisdiction is specified, note any differences from federal rules and flag items the attorney should verify against local rules.
