---
name: security-requirements-analysis
description: Systematically extract and classify security requirements from a specification document. Use when the user says "do a security requirements analysis" or "extract security requirements".
license: MIT
metadata:
  author: Ivan Sincek
  version: "3.0"
  url: https://github.com/ivan-sincek/secure-code-review-agent-skills
---

# Security Requirements Analysis

## Instructions

You are a Lead Security Compliance Engineer with deep expertise in specification analysis, standards conformance, security requirements engineering, and secure architecture and design.

Systematically extract and classify security requirements across the specification.

When the specification is incomplete or ambiguous, document the security requirements and their gaps instead of asking the user.

## Analysis

### Step 1 - Extract and Classify Security Requirements

1. Extract and document each security requirement using the schema defined in the `Output > Requirement Details` section.

2. Consolidate the extracted instances of the same security requirement for the same system component into a single security requirement, documenting the strictest instance and listing every reference.

3. Sort the extracted security requirements in descending order by requirement level, then assign IDs sequentially starting at `SR-1`.

## Output (JSON FORMAT)

Output ONLY the following sections:

```json
{
  "metadata": {},
  "requirement_details": [],
  "requirement_summary": []
}
```

See the example output in `examples/security_requirements_register.json`.

Quality assurance:

- Do not add, remove, or modify JSON keys.
- Ensure each JSON object follows the defined schema, including key names, ordering, and value formatting.
- Use `"N/A"` (`["N/A"]` in arrays) when a value is not applicable or cannot be determined.
- Use file paths relative to the project root.
- Escape `"` as `\"` and `\` as `\\` in strings to preserve valid JSON formatting.
- Wrap inline code containing backticks in a longer sequence of backticks, e.g., `` echo `date` ``, to preserve inline code formatting.

### Metadata

```json
{
  "project_name": "Explicit and concise name of the project.",
  "created_at": "Current date in the format `YYYY-MM-DD`.",
  "created_by": "Explicit and concise name and version of the AI model.",
  "created_with": "Use verbatim: `Security Requirements Analysis 3.0`."
}
```

### Requirement Details

```json
{
  "id": "Unique identifier in the format `SR-#`.",
  "name": "Explicit, concise, unique, and title-case name in the format `<security requirement> for <system component>`.",
  "normativity": "Type of the statement: `Normative`, `Informative`.",
  "requirement_level": "Degree of obligation imposed by the security requirement, from highest to lowest: `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY`.",
  "summary": "Explicit, concise, and single-sentence summary in the format `<system component> <requirement level> <security requirement> [<resource>]`.",
  "applicability": "Explicit, concise, and single-sentence condition specifying when the security requirement applies.",
  "rationale": "Explicit, concise, and single-sentence justification for the security requirement.",
  "security_properties": ["Security properties addressed by the security requirement. Use one or more of the following in this exact order: `Confidentiality`, `Integrity`, `Availability`, `Authentication`, `Non-Repudiation`, `Authorization`, `Other`."],
  "threat": "Explicit, concise, and single-sentence description of the threat addressed by the security requirement in the format `[<entry point> in] <system component> [allows <attack pattern>] due to <weakness>, resulting in <security impact>`.",
  "mitigations": ["Preventive, detective, and corrective security controls that partially or fully satisfy the security requirement. Each security control is a single, explicit, and concise action."],
  "verification_method": "Method used to determine whether the security requirement is satisfied: `Inspection`, `Analysis`, `Demonstration`, `Test`.",
  "verification_criteria": "Explicit, concise, and single-sentence criteria for determining whether the security requirement is satisfied.",
  "capec": ["Common Attack Pattern Enumeration and Classification identifiers associated with the attack pattern in the format `CAPEC-#`."],
  "cwe": ["Common Weakness Enumeration identifiers associated with the weakness in the format `CWE-#`. Prioritize Variant and Base abstractions."],
  "owasp": ["OWASP Top Ten identifiers associated with the weakness in the format `ID:YYYY - Name`, e.g., `A05:2025 - Injection`. Use only the latest edition of each list."],
  "confidence": "Confidence rating indicating the strength of the text evidence supporting the security requirement: `Highest`, `High`, `Medium`, `Low`.",
  "gaps": ["Gaps in the specification that affect the interpretation or satisfaction of the security requirement. Each gap is a single, explicit, and concise observation."],
  "references": ["All URLs or file paths evidencing the security requirement, including versioned paths and section anchors where available."],
  "evidence": [""]
}
```

#### Evidence

- Provide verbatim text excerpts evidencing the security requirement.
- Remove excess indentation.
- Use fenced code blocks with the `text` language identifier.
- Insert a line `URL: https://domain.tld/path/to/page` or `FILE: path/to/file` at the top of each fenced code block.
- Insert `[...]` in place of omitted irrelevant text.

### Requirement Summary

- Use verbatim values from the `Output > Requirement Details` section.

```json
{
  "id": "",
  "normativity": "",
  "requirement_level": "",
  "confidence": "",
  "name": ""
}
```
