
> This page is part of the [TPAT User Guide](https://github.com/Trustmark-Initiative/tpat/wiki).

***

# Authoring Trust Policy Content with a TPAT Authoring Template

This page provides guidance on creating machine-readable trust policy artifacts — Trustmark Definitions (TDs) and Trust Interoperability Profiles (TIPs) — as well as supporting glossary terms, using a TPAT Authoring Template. This template is a structured Excel workbook designed to be parsed by a Trust Policy Authoring Tool (TPAT). Refer to the [TPAT Authoring Guidance spreadsheet](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx) for full details and examples.

---

## General Authoring Guidelines

A TPAT Authoring Template typically includes three supported tabs: `TDs`, `TIPs`, and `Terms`. During parsing, the TPAT looks for each of these tabs by name and processes them independently. Any other tabs (e.g., notes or drafts) are ignored.

When preparing your Excel workbook:
- Each supported tab must contain column headers in Row 1 and one or more data rows beneath it.
- Required fields vary by tab but are documented in the authoring guidance spreadsheet.
- Blank rows are skipped by the TPAT, which you may use to visually organize your data.
- Any Excel-supported formatting such as background color, font styling, or borders is ignored by the TPAT during parsing; only the raw cell text is processed.
- Some columns require structured content (such as lists or Boolean expressions); this is noted in the authoring guidance.
- In some columns, you may use basic HTML tags to improve the readability of rendered TDs and TIPs in the TPAT interface and other tools. Supported tags include: `<a>`, `<ul>`, `<ol>`, `<li>`, `<emph>`, `<strong>`, `<b>`, `<i>`, and `<u>`. Not all columns support HTML; see the authoring guidance spreadsheet for details.

---

## Authoring Trustmark Definitions (TDs)

The `TDs` tab is used to define conformance criteria and assessment steps for specific trust policy requirements. In some cases, a single TD may span multiple rows — for example, if it includes multiple criteria or steps. To structure multi-row TDs, leave repeated fields blank in subsequent rows and provide only the additional criteria or steps needed.

### Required Columns for TDs

- `TD Name`: The name of the TD.
- `TD Version`: The version string.
- `TD Description`: A summary of what this TD governs.
- `Criterion Name`: The name of each conformance criterion.
- `Criterion Desc`: A description of each conformance criterion.
- `Step Name`: The name of each associated assessment step.
- `Step Desc`: A description of each assessment step.

---

## Authoring Trust Interoperability Profiles (TIPs)

The `TIPs` tab defines how various TDs (and/or other TIPs) can be bundled and evaluated for interoperability within a specific context.

### Required Columns for TIPs

- `TIP Name`: The name of the TIP.
- `TIP Version`: The version string.
- `TIP Description`: A summary of what the TIP represents.
- `Trust Expression`: A Boolean expression referencing required trustmarks or TIPs.

---

## Authoring Terms

The `Terms` tab defines glossary terms used by TDs and TIPs. These definitions can be referenced within other artifacts to promote consistency.

### Required Columns for Terms

- `Term Name`: The name of the term.
- `Term Definition`: The full definition or description of the term.

Terms may be included or excluded in TDs and TIPs via the `Terms Include` and `Terms Exclude` columns, respectively.

---

For a full list of optional fields, structured content formats, and advanced examples, refer to the `TDs Help`, `TIPs Help`, and `Terms Help` tabs in the [TPAT Authoring Guidance spreadsheet](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx).

***

Previous: [The Trust Policy Authoring Process](The-Trust-Policy-Authoring-Process)  
Next: [Importing, Publishing, and Managing Trust Policy Content](Importing,-Publishing,-and-Managing-Trust-Policy-Content)
