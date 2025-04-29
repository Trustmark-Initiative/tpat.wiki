> This page is part of the [TPAT User Guide](https://github.com/Trustmark-Initiative/tpat/wiki).

***

# Authoring Trust Policy Content with a TPAT Authoring Template

This page provides detailed guidance on authoring machine-readable trust policy artifacts in the form of Trustmark Definitions (TDs) and Trust Interoperability Profiles (TIPs) using a TPAT Authoring Template, which is an Excel workbook that has a predefined structure with specific named tabs and specific named columns within those tabs, designed to be parsable by a Trust Policy Authoring Tool (TPAT). Refer to the [TPAT Authoring Guidance](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx) for additional guidance as you read through this page.

---

## Authoring Trustmark Definitions (TDs)

A TPAT allows you to upload one or more Excel workbooks with source data for your TDs and other information. It then parses the source data, checks the data for syntactic and semantic errors, and imports the data if no errors were found.

When authoring TDs, keep the following requirements and guidelines in mind:

1. During the parsing stage, the TPAT looks for a tab in your Excel workbook named `TDs` to find any TDs that you want to publish. Note that the TPAT also looks for tabs named `TIPs` and `Terms`. All tabs with names other than `TDs`, `TIPs`, and `Terms` are ignored by the TPAT during parsing, so you can add additional tabs to capture miscellaneous authoring notes or other related information if necessary.

2. Within the `TDs` tab, the TPAT looks for specific column headers in Row 1, and it extracts and parses information from those columns to produce the TDs and populate each specific field of each TD. For each TD, some columns are mandatory, and others are optional. See the list of column names below for more information about this.

3. In general, the TPAT assumes that each row of the `TDs` tab (not including Row 1) contains source data for one TD. In some cases, it may be necessary to use multiple rows of the tab to define a TD. This will happen if you want to create a TD with more than one conformance criterion and/or more than one assessment step. When creating a multi-row TD, leave all cells blank in each row below the first row for the TD, except for the cells that contain the additional conformance criteria and/or assessment steps you want to define for the TD.

4.  If you leave a row completely blank, the TPAT will skip over it during processing. This can be helpful if you want to organize your TD source content into logical groupings. In addition, any Excel-supported formatting that you add to the cells in the `TDs` tab (e.g., cell background color, cell text color, cell text formatting, cell borders, etc.) will be ignored by the TPAT during processing; the TPAT will only process the actual text content of the cells, not the Excel formatting of the cells. You may find this feature useful, as it affords you many ways in which to organize and highlight various aspects of your TD source content during the authoring process.

5. Some columns in your TDs tab must contain structured content. That means when a TPAT parses cells in that column, it looks for a specific texual structure and interprets the data according to that structure.

6. In some columns, your content may include basic HTML tags to support readability of a TD when it is displayed in the TPAT and other trustmark framework software tools. Supported HTML tags include `<a>` (anchor/link), `<ul>` (unordered list), `<ol>` (ordered list), `<li>` (list item), `<emph>` (emphasis), `<strong>` (strong importance), `<b>` (bold text), `<i>` (italicized text), and `<u>` (underlined text).

### Required Columns for a TD

The following columns are required within the `TDs` tab in your Excel workbook.

- `TD Name`: Contains the name of the TD.
- `TD Version`: Contains the version of the TD.
- `TD Description`: Contains a description of the TD.
- `Criterion Name`: Contains the name of a conformance criterion.
- `Criterion Desc`: Contains the description of a conformance criterion.
- `Step Name`: Contains the name of an assessment step.
- `Step Desc`: Contains the description of an assessment step.

For a complete list of all supported columns in the `TDs` tab, as well as much more detailed TD authoring guidance and examples, refer to the [TPAT Authoring Guidance](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx) and look at the `TDs Help` tab and the `TDs` tab.

---

## Authoring Trust Interoperability Profiles (TIPs)

A TPAT allows you to upload one or more Excel workbooks with source data for your TIPs and other information. It then parses the source data, checks the data for syntactic and semantic errors, and imports the data if no errors were found. Note that you can include TIPs and TDs in the same Excel workbook.

When authoring TIPs, keep the following requirements and guidelines in mind:

1. During the parsing stage, the TPAT looks for a tab in your Excel workbook named `TIPs` to find any TIPs that you want to publish. Note that the TPAT also looks for tab named `TDs` and `Terms`. All tab with names other than `TDs`, `TIPs`, and `Terms` are ignored by the TPAT during parsing, so you can add additional tabs to capture miscellaneous authoring notes or other related information if necessary.

2. Within the `TIPs` tab, the TPAT looks for specific column headers in Row 1, and it extracts and parses information from those columns to produce the TIPs and populate each specific field of each TIP. For each TIP, some columns are mandatory, and others are optional. See the list of column names below for more information about this.

3. The TPAT assumes that each row of the `TIPs` tab (not including Row 1) contains source data for one TIP. However, if you leave a row completely blank, the TPAT will skip over it during processing. This can be helpful if you want to organize your TIP source content into logical groupings. In addition, any Excel-supporeted formatting that you add to the cells in the `TIPs` tab (e.g., cell background color, cell text color, cell text formatting, cell borders, etc.) will be ignored by the TPAT during processing; the TPAT will only process the actual text content of the cells, not the Excel formatting of the cells. You may find this feature useful, as it affords you many ways in which to organize and highlight various aspects of your TIP source content during the authoring process.

4. Some columns in your TIPs tab must contain structured content. That means when a TPAT parses cells in that column, it looks for a specific texual structure and interprets the data according to that structure.

5. In some columns, your content may include basic HTML tags to support readability of a TIP when it is displayed in the TPAT and other trustmark framework software tools. Supported HTML tags include `<a>` (anchor/link), `<ul>` (unordered list), `<ol>` (ordered list), `<li>` (list item), `<emph>` (emphasis), `<strong>` (strong importance), `<b>` (bold text), `<i>` (italicized text), and `<u>` (underlined text).

### Required Columns for a TIP

The following columns are required within the `TIPs` tab in your Excel workbook.

- `TIP Name`: Contains the name of the TIP.
- `TIP Version`: Contains the version of the TIP.
- `TIP Description`: Contains a description of the TIP.
- `Trust Expression`: Contains a Boolean expression that can be used to compute whether an entity satisfies this TIP based on its possession of specific trustmarks issued under referenced trustmark definitions (TDs) and/or based on its satisfaction of other TIPs that are referenced by this TIP.

For a complete list of all supported columns in the `TIPs` tab, as well as much more detailed TIP authoring guidance and examples, refer to the [TPAT Authoring Guidance](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx) and look at the `TIPs Help` tab and the `TIPs` tab.

---

## Authoring Terms

The `Terms` tab provides basic reference information for authors of terms that will be included in trustmark definitions (TDs) and/or trust interoperability profiles (TIPs). You can include terms in TDs and/or TIPs by including their term names in the `Terms Include` column or by excluding thee term names from the `Terms Exclude` column on the `TDs` and `TIPs` tabs. See the `TDs Help` and `TIPs Help` tabs for more information.

When authoring terms, keep the following requirements and guidelines in mind:

1. During the parsing stage, a TPAT looks for a tab in your Excel workbook named `Terms` to find any terms that you want to publish. Note that the TPAT also looks for tabs named `TDs` and `TIPs`. All tabs with names other than `TDs`, `TIPs`, and `Terms` are ignored by the TPAT during parsing, so you can add additional tabs to capture miscellaneous authoring notes or other related information if necessary.

2. Within the `Terms` tab, the TPAT looks for specific column headers in Row 1, and it extracts and parses information from those columns to produce the TIPs and populate each specific field of each TIP. For each TIP, some columns are mandatory, and others are optional. See the list of column names below for more information about this.

3. The TPAT assumes that each row of the `Terms` tab (not including Row 1) contains source data for one term.

4. Some columns in your `Terms` tab must contain structured content. That means when a TPAT parses cells in that column, it looks for a specific texual structure and interprets the data according to that structure.

5. In some columns, your content may include basic HTML tags to support readability of a TIP when it is displayed in the TPAT and other trustmark framework software tools. Supported HTML tags include `<a>` (anchor/link), `<ul>` (unordered list), `<ol>` (ordered list), `<li>` (list item), `<emph>` (emphasis), `<strong>` (strong importance), `<b>` (bold text), `<i>` (italicized text), and `<u>` (underlined text).

### Required Columns

The following columns are required within the `Terms` tab in your Excel workbook.

- `Term Name`: Contains the name of the term.
- `Term Definition`: Contains the definition of the term.

For a complete list of all supported columns in the `Terms` tab, as well as much more detailed term authoring guidance and examples, refer to the [TPAT Authoring Guidance](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx) and look at the `Terms Help` tab and the `Terms` tab.

***

Previous: [The Trust Policy Authoring Process](The-Trust-Policy-Authoring-Process) | Next: [Importing, Publishing, and Managing Trust Policy Content](Importing,-Publishing,-and-Managing-Trust-Policy-Content)