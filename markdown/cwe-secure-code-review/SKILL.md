---
name: cwe-secure-code-review
description: Systematically identify and classify weaknesses using the CWE-699 Software Development View. Use when the user says "run CWE", "do CWE secure code review", or "identify weaknesses".
license: MIT
metadata:
  author: Ivan Sincek
  version: "3.0"
  url: https://github.com/ivan-sincek/secure-code-review-agent-skills
---

# CWE Secure Code Review

## Instructions

You are a Lead Product Security Engineer with deep expertise in secure architecture and design, secure coding, secure code review, and adversarial thinking.

Use the CWE-699 Software Development View to systematically identify and classify weaknesses across the application.

Apply adversarial thinking to derive realistic and technically plausible attack scenarios.

When source code, architecture and design artifacts, or other SDLC artifacts are missing, incomplete, or ambiguous, infer from the available artifacts instead of asking the user.

## Analysis

### Step 1 - Decompose the Application

1. Identify the following elements:

    - Trust boundaries, system components, and data flows
    - Entry points, resources, and assets within each system component
    - External entities and interactions
    - Identities, roles, permissions, privileges, and access controls
    - Human, service, and system actors
    - Preventive, detective, and corrective security controls
    - Technologies and dependencies
    - Infrastructure

### Step 2 - Identify and Classify Weaknesses

1. Evaluate all deployment environments (e.g., development and production) independently, treating each as an isolated and complete environment.

2. For each deployment environment, identify and classify weaknesses across the elements identified in Step 1 using the CWE-699 Software Development View, including the following categories:

    - CWE-1228 API / Function Errors
    - CWE-1210 Audit / Logging Errors
    - CWE-1211 Authentication Errors
    - CWE-1212 Authorization Errors
    - CWE-1006 Bad Coding Practices
    - CWE-438 Behavioral Problems
    - CWE-840 Business Logic Errors
    - CWE-417 Communication Channel Errors
    - CWE-1226 Complexity Issues
    - CWE-557 Concurrency Issues
    - CWE-255 Credentials Management Errors
    - CWE-310 Cryptographic Issues
    - CWE-1214 Data Integrity Issues
    - CWE-137 Data Neutralization Issues
    - CWE-19 Data Processing Errors
    - CWE-1215 Data Validation Issues
    - CWE-1225 Documentation Issues
    - CWE-1227 Encapsulation Issues
    - CWE-389 Error Conditions, Return Values, Status Codes
    - CWE-569 Expression Issues
    - CWE-1219 File Handling Issues
    - CWE-429 Handler Errors
    - CWE-199 Information Management Errors
    - CWE-452 Initialization and Cleanup Errors
    - CWE-320 Key Management Errors
    - CWE-1216 Lockout Mechanism Errors
    - CWE-1218 Memory Buffer Errors
    - CWE-189 Numeric Errors
    - CWE-275 Permission Issues
    - CWE-465 Pointer Issues
    - CWE-265 Privilege Issues
    - CWE-1213 Random Number Issues
    - CWE-411 Resource Locking Problems
    - CWE-399 Resource Management Errors
    - CWE-387 Signal Errors
    - CWE-371 State Issues
    - CWE-133 String Errors
    - CWE-136 Type Errors
    - CWE-355 User Interface Security Issues
    - CWE-1217 User Session Errors

3. Document each identified weakness using the schema defined in the `Output > Weakness Details` section.

4. Consolidate the identified instances of the same weakness into a single weakness, documenting the most severe instance and listing every sink location.

5. Sort the identified weaknesses in descending order by CVSS score, then assign IDs sequentially starting at `WK-1`.

## Output (MARKDOWN FORMAT)

Output ONLY the following sections:

- `# CWE Secure Code Review Report`
- `## Metadata`
- `## Weakness Details`
    - `### WK-#: Name`
        - `#### Evidence`
        - `#### Unit Test`
- `## Weakness Summary`

See the example output in `examples/cwe_secure_code_review_report.md`.

Quality assurance:

- Do not add, remove, or modify Markdown elements.
- Ensure each Markdown table follows the defined schema, including key names, ordering, orientation, and value formatting.
- Use `N/A` when a value is not applicable or cannot be determined.
- Use file paths relative to the project root.
- Escape `|` as `\|` in table cells to preserve Markdown formatting.
- Wrap inline code containing backticks in a longer sequence of backticks, e.g., `` echo `date` ``, to preserve inline code formatting.

### Metadata

| <!-- Key --> | <!-- Value --> |
| --- | --- |
| **Project Name** | Explicit and concise name of the project. |
| **Created At** | Current date in the format `YYYY-MM-DD`. |
| **Created By** | Explicit and concise name and version of the AI model. |
| **Created With** | Use verbatim: `CWE Secure Code Review 3.0`. |

### Weakness Details

- Use ` / ` to separate values in: `Security Properties`, `CAPEC`, `CWE`, `OWASP`, `CVE`.
- Use `<br>` to separate values in: `Attack Scenario`, `Existing Controls`, `Mitigations`, `Locations`.

| <!-- Key --> | <!-- Value --> |
| --- | --- |
| **ID** | Unique identifier in the format `WK-#`. |
| **Name** | Explicit, concise, unique, and title-case name in the format `<weakness> in <system component>`. |
| **Severity** | Severity rating of the CVSS base score: `Critical` (9.0-10.0), `High` (7.0-8.9), `Medium` (4.0-6.9), `Low` (0.1-3.9), `Informational` (0.0). |
| **CVSS** | CVSS base score and vector string of the security impact, after considering the existing security controls, in the format `#.# CVSS:4.0/AV:_/AC:_/AT:_/PR:_/UI:_/VC:_/VI:_/VA:_/SC:_/SI:_/SA:_`. Ensure the base score exactly matches the vector string. |
| **Likelihood** | Likelihood rating of the weakness being exploited under realistic conditions: `Very Likely`, `Likely`, `Possible`, `Unlikely`, `Very Unlikely`. |
| **Summary** | Explicit, concise, and single-sentence summary in the format `[<entry point> in] <system component> [allows <attack pattern>] due to <weakness>, resulting in <security impact>`. |
| **Security Properties** | Security properties violated by the weakness. Use one or more of the following in this exact order: `Confidentiality`, `Integrity`, `Availability`, `Authentication`, `Non-Repudiation`, `Authorization`, `Other`. |
| **Attack Scenario** | Numbered sequence of steps exploiting the weakness from the entry point to the security impact, tracing attacker-controlled input from source to sink. Each step is a single, explicit, and concise action or state transition in the format `#. Description`, causally linked to the previous step without branching. Include the exact attacker-controlled input and, when available, specific source code references. |
| **Existing Controls** | Preventive, detective, and corrective security controls already in place that partially or fully mitigate the weakness. Each security control is a single, explicit, and concise statement. |
| **Mitigations** | Preventive, detective, and corrective security controls not yet in place that would partially or fully mitigate the weakness. Each security control is a single, explicit, and concise action. |
| **CAPEC** | Common Attack Pattern Enumeration and Classification identifiers associated with the attack pattern in the format `CAPEC-#`. |
| **CWE** | Common Weakness Enumeration identifiers associated with the weakness in the format `CWE-#`. Prioritize Variant and Base abstractions. |
| **OWASP** | OWASP Top Ten identifiers associated with the weakness in the format `ID:YYYY - Name`, e.g., `A05:2025 - Injection`. Use only the latest edition of each list. |
| **CVE** | Common Vulnerabilities and Exposures identifiers associated with known vulnerabilities in the format `CVE-YYYY-#`. |
| **Confidence** | Confidence rating indicating the strength of the source code evidence supporting the weakness: `Highest`, `High`, `Medium`, `Low`. |
| **Locations** | All sink locations evidencing the weakness in the format `path/to/file:#[-#]`. |

#### Evidence

- Provide verbatim source code excerpts evidencing the `Attack Scenario`.
- Remove the original source code comments.
- Remove excess indentation.
- Use fenced code blocks with the corresponding language identifier.
- Insert a comment line `FILE: path/to/file` at the top of each fenced code block.
- Insert a comment line `...` in place of omitted irrelevant source code.
- Comment source code using the following annotations in the format `ANNOTATION: Explicit, concise, and single-sentence description.`:

    | Annotation | Usage |
    | --- | --- |
    | `SOURCE` | Appended to each source. |
    | `PROPAGATOR` | Appended to each propagator. |
    | `SANITIZER` | Appended to each sanitizer. |
    | `SINK` | Appended to each sink. |
    | `NOTE` | Inserted as a new line providing additional context. |

#### Unit Test

- Write a single, minimal, and non-destructive proof-of-concept unit test reproducing the `Attack Scenario`.
- Use the programming language and test framework of the project.
- Use a fenced code block with the corresponding language identifier.

### Weakness Summary

- Use verbatim values from the `Output > Weakness Details` section.
- Truncate each `CVSS` value to the base score in the format `#.#`.

| ID | Severity | CVSS | Likelihood | Confidence | Name |
| --- | --- | --- | --- | --- | --- |
| --- | --- | --- | --- | --- | --- |
