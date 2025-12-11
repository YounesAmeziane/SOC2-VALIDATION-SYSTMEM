# Scope of project blyat
This project aims to develop a local SOC 2 Validation Engine capable of analyzing SOC 2 reports and producing an objective security assurance score along with a concise narrative evaluation. The system will run entirely on local infrastructure, using a combination of deterministic rule-based extraction and a lightweight local LLM to interpret unstructured report sections.

The validator will ingest a SOC 2 report (PDF or text), extract key audit attributes, evaluate the strength and completeness of the audit, assess control effectiveness, and compute an overall security score from 0 to 100. The output will include:

- **Security Assurance Score**
A numerical rating assessing overall control maturity and audit strength.

- **Security Rating Category**
High / Medium / Low based on weighted scoring across assurance, scope, effectiveness, and recency.

- **Brief Evaluation Narrative**
A short, professionally worded summary describing the SOC 2 report’s strengths, weaknesses, and any scope limitations.

The system will rely on hybrid extraction:

- **Rule-based parsing** for structured elements (e.g., Type I vs Type II, opinion type, reporting period, TSC coverage).

- **Local LLM-based interpretation** for nuanced sections such as control exceptions, subservice organization scope, and complementary user controls.

This project will deliver a fully automated, locally hosted SOC 2 evaluator capable of supporting due diligence, vendor assessment, and internal security review workflows without reliance on external cloud services.

### Features to extract:
- How strong the audit is (Type I vs II, opinion, period)
- How broad the scope is (which TSCs, what’s carved out)
- How effective the controls are (exceptions, severities)
- How fresh the report is (recency)
- How much risk is pushed to the customer (CUECs)

### How strong the audit is (Type I vs II, opinion, period)
1. Report type (Type I vs Type II)

Look for phrases like:

- "SOC 2 Type II" / "SOC 2 Type 2"
- "SOC 2 Type I" / "SOC 2 Type 1"

```
import re
def extract_report_type(text: str) -> str:
    if re.search(r"type\s*ii|type\s*2", text, re.I):
        return "type_2"
    if re.search(r"type\s*i\b|type\s*1\b", text, re.I):
        return "type_1"
    return "unknown"
```


2. Period covered (recency)

In the auditor’s opinion section you’ll see something like:
“…for the period from January 1, 2024 to December 31, 2024…”

Use a date regex and grab the two dates:
```
def extract_period(text: str):
    # naive example, you’d refine this
    m = re.search(r"from\s+(.*?)\s+to\s+(.*?)[\.,]", text, re.I)
    if not m:
        return None, None
    start_raw, end_raw = m.groups()
    # parse with dateutil
    from dateutil import parser
    try:
        start = parser.parse(start_raw, fuzzy=True).date()
        end = parser.parse(end_raw, fuzzy=True).date()
        return start, end
    except Exception:
        return None, None
```

3. Trust Services Criteria (TSC) covered

Check for keywords in the “Scope” / “Criteria” sections:
```
def extract_trust_criteria(text: str):
    crit = []
    if re.search(r"security", text, re.I):
        crit.append("security")
    if re.search(r"availability", text, re.I):
        crit.append("availability")
    if re.search(r"confidentiality", text, re.I):
        crit.append("confidentiality")
    if re.search(r"processing integrity", text, re.I):
        crit.append("processing_integrity")
    if re.search(r"\bprivacy\b", text, re.I):
        crit.append("privacy")
    return sorted(set(crit))
```


4. Opinion type

Look at the “Independent Service Auditor’s Report” and hunt for typical opinion language:

- “In our opinion, in all material respects…” → unqualified
- “except for the matter described…” → qualified
- “do not present fairly…” → adverse
- “we do not express an opinion” → disclaimer

This is still doable with simple keyword heuristics:

```
def extract_opinion(text: str) -> str:
    t = text.lower()
    if "do not express an opinion" in t or "we are unable to express an opinion" in t:
        return "disclaimer"
    if "do not present fairly" in t or "adverse opinion" in t:
        return "adverse"
    if "except for" in t or "qualified opinion" in t:
        return "qualified"
    if "in our opinion" in t and "in all material respects" in t:
        return "unqualified"
    return "unknown"
```

3. Putting it together: hybrid extractor

So your overall extraction pipeline looks like:

1. PDF → text
Use pypdf / pdfplumber to get one big string.

2. Locate key sections (regex headings & split into chunks):

- ```auditor_opinion_text```

- ```system_description_text```

- ```results_of_tests_text```

- ```cuecs_text```

- ```scope_subservice_text```

2. Apply rules where deterministic:

```report_type = extract_report_type(full_text)```

```period_start, period_end = extract_period(auditor_opinion_text)```

```opinion = extract_opinion(auditor_opinion_text)```

```trust_criteria = extract_trust_criteria(system_description_text)```

3. Apply LLM where fuzzy:

```exceptions = extract_exceptions_llm(results_of_tests_text)```

```cuecs = extract_cuecs_llm(cuecs_text)```

```scope_info = extract_scope_llm(scope_subservice_text)```

**Assemble your Soc2Metadata object from all of the above.**

### Judging a report

1. SCORE = SUM(Weighted Subscores)

We judge SOC 2 on 5 pillars:

| Pillar                | Weight   | Meaning                                                                                                    |
| ------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------- |
| **Assurance Strength**    | 0–30 pts | Whether it’s Type I or Type II, length of audit period, and the auditor’s opinion (clean, qualified, etc.)     |
| **Control Effectiveness** | 0–30 pts | Number and severity of exceptions, presence of repeat findings, and whether remediation is documented/verified |
| **Scope Coverage**        | 0–25 pts | Trust Services Criteria included, clarity of system boundaries, and amount of carve-outs/exclusions            |
| **Recency / Freshness**   | 0–10 pts | Age of the SOC 2 report relative to “acceptable staleness” (12 months typical)                                 |
| **Residual Risk**         | 0–5 pts  | Strength/weakness of CUECs, complementary subservice controls, and how much workload shifts to the customer    |

Total: 0–100 points.

#### A. ASSURANCE STRENGTH (0–30 pts)
**Report Type:**
- Type II → +15
- Type I → +5
- Unknown → 0

**Opinion:**
- Unqualified opinion → +15
- Qualified opinion → +5
- Adverse / Disclaimer → -10 (heavy penalty)

Total range after clamping: 0–30

##### B. CONTROL EFFECTIVENESS (0–30 pts)

Based on LLM-extracted exceptions:

**Exception penalties:**
- Low severity → -2
- Medium severity → -5
- High severity → -12

**Bonus:**

- If auditor notes remediation actions → +2
- If exceptions are only procedural, not security-critical → +1

Additional risk if exceptions touch critical domains:

- Access Control → extra -5
- Logging/Monitoring → extra -5
- Incident Response → extra -4
- Encryption / Key Management → extra -6

This pillar is the heart of judging security posture.

#### C. SCOPE COVERAGE (0–25 pts)
Trust Services Criteria:

**Security → baseline, required**

- Availability → +3
- Confidentiality → +3
- Processing Integrity → +2
- Privacy → +3

**Subservice organizations:**

- Inclusive method → +4
- Carve-out method → -4 (because risk shifts outward)

**System boundaries:**

- Covers all production systems → +6
- Covers partial systems → +2
- Very restricted scope → -5

#### D. RECENCY (0–10 pts)

Based on period end date:

- < 12 months old → +10
- 12–18 months → +5
- 18–24 months → +2
- 24 months → 0

#### E. RESIDUAL RISK (0–5 pts)

Evaluates CUECs (customer responsibilities) and shared responsibility:

**CUECs:**

- All standard → 0
- Some operationally heavy → -2
- Critical CUECs (e.g., customer must enforce access logs themselves) → -5

### FINAL SCORE MAPPING

We map the final score to qualitative categories:

Score	Rating
- 80–100:   High security assurance
- 60–79:    Medium security assurance
- 0–59:     Low security assurance

### HOW THE MODEL GENERATES THE “BRIEF TEXT”

After scoring, the system will produce a narrative like:

```
“This SOC 2 Type II report includes an unqualified opinion and covers Security, Availability, and Confidentiality over a 12-month period. The audit reveals strong control effectiveness with only minor exceptions related to procedural review. Subservice organizations were assessed using an inclusive method, increasing the scope completeness. The report is recent, and residual customer responsibilities are minimal. Overall, this results in a high security assurance score of 87/100.”
```

### TL;DR — JUDGMENT PIPELINE

**Extract features → Score each pillar → Sum → Assign rating → Write narrative**