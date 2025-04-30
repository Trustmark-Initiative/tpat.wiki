> This page is part of the [TPAT User Guide](https://github.com/Trustmark-Initiative/tpat/wiki).

***

The Trust Policy Authoring Tool (TPAT) allows communities and organizations to import, validate, and publish trust policy artifacts — including Trustmark Definitions (TDs) and Trust Interoperability Profiles (TIPs). These artifacts form the backbone of formal trust policies used in digital ecosystems.

This page walks through the full workflow: from preparing your source spreadsheet, to importing it into the TPAT, managing its staging status in the Development repository, and finally promoting it to Production for external use.

## Table of Contents

- [Overview: Development vs. Production Repositories](#overview-development-vs-production-repositories)
- [Preparing Your Trust Policy Spreadsheet](#preparing-your-trust-policy-spreadsheet)
- [Note on Separation of Tooling and Governance](#note-on-separation-of-tooling-and-governance)
- [Importing Content into the Development Repository](#importing-content-into-the-development-repository)
- [Managing Content in the Development Repository](#managing-content-in-the-development-repository)
- [Publishing Content from Development to Production](#publishing-content-from-development-to-production)
- [Viewing Published Content in Production](#viewing-published-content-in-production)

---

## Overview: Development vs. Production Repositories

The TPAT internally maintains two repositories:

- The **Development repository** is the staging area where all newly imported content lives. This repository is visible only to TPAT administrators via the management UI. It allows you to validate and review trust policy artifacts before publishing.

- The **Production repository** contains finalized, published artifacts. Only artifacts in Production are visible to external systems via TPAT's public-facing UI and API.

Key concept: the Development repository always contains the full contents of the Production repository *plus* any newly imported but unpublished artifacts. Promotion from Development to Production is a deliberate action that must be initiated through the admin interface.

---

## Preparing Your Trust Policy Spreadsheet

Trust policy artifacts are authored using a structured Excel spreadsheet, which is parsed by the TPAT during import. Each artifact type — Trustmark Definition (TD) or Trust Interoperability Profile (TIP) — is authored on its own worksheet. Additional sheets (such as `Terms`) may be used to help manage definitions and reuse common language, but are not required and are not treated as standalone artifacts. To begin:

- Download the latest [TPAT Authoring Guidance](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx) spreadsheet.
- Populate one or more of the following tabs in the spreadsheet as needed:
  - `TDs` for Trustmark Definitions
  - `TIPs` for Trust Interoperability Profiles
- Follow the instructions embedded in the spreadsheet's help tabs to ensure correct formatting and column structure.

---

## Note on Separation of Tooling and Governance

The TPAT is designed to assist with the structured publication of Trustmark Definitions (TDs) and Trust Interoperability Profiles (TIPs), but it does **not** enforce or prescribe how communities should **govern** the development of that content. In other words:

- **The TPAT is a technical publishing tool**. It helps you format, validate, and publish TDs and TIPs in a machine-readable, interoperable format.
- **Your governance model is up to you**. Each community or organization defines how trust policies are authored, reviewed, approved, and versioned.
- The TPAT accepts artifacts as long as they are properly structured and internally consistent. It does not evaluate the substance of trust requirements or enforce editorial workflows.

This separation allows communities to adopt whatever policy development workflows they choose — formal or informal — while still using TPAT to publish content in a consistent and interoperable format.

---

## Importing Content into the Development Repository

Once your source spreadsheet is ready, you can upload it to the TPAT for validation and staging. To import:

1. Navigate to **"Manage Trust Policy Content"** in the TPAT Admin dashboard.  
2. Click **"Import Spreadsheet"** and upload your Excel file.  
3. TPAT will automatically validate the structure and content of your file. Validation includes:
   - Checking for required columns  
   - Confirming moniker format and uniqueness  
   - Verifying structured fields and conformance logic  

If any validation issues are found, the TPAT will provide a list of specific errors you must correct in your spreadsheet. Once the file passes validation, all artifacts are added to the Development repository. At this point, they are fully visible to administrators but are not yet published or externally accessible.

---

## Managing Content in the Development Repository

After import, you can review your artifacts via the Development repository view. This view allows you to:

- Browse all imported Trustmark Definitions and TIPs  
- See which artifacts were newly added versus already in Production  
- Review artifact metadata, such as name, version, moniker, and status  

**Important:** The TPAT does not support direct editing of any artifact from the UI. If you wish to modify an artifact (e.g., update a conformance criterion or fix a typo), you must return to your source spreadsheet, make the edits there, and re-import the file.

Additionally, the TPAT provides several repository management controls:

- **Clear Development Repository** – Deletes all artifacts from Development while leaving Production untouched.  
- **Clear All Repositories** – Deletes both Development and Production content. Use with caution.

---

## Publishing Content from Development to Production

Once you are satisfied with the content in Development, you can promote selected artifacts to Production. To publish:

1. From the **Development Repository** view, select the TDs and TIPs you want to promote.  
2. Click **"Publish to Production"**.  
3. The TPAT will move the selected artifacts into Production. If an artifact with the same moniker and version already exists in Production, it will be overwritten.  
4. The published artifacts immediately become available through the public-facing TPAT UI and API endpoints.  

---

## Viewing Published Content in Production

To view your finalized artifacts:

- Navigate to **"Manage Trust Policy Content" → "Production Repository"**.  
- Here, you’ll see only those artifacts that have been promoted from Development.

These artifacts are:

- Available through the TPAT's public interface  
- Discoverable by external systems via the TPAT REST API  
- Immutable in the UI — any changes require re-authoring and re-import  

To verify how your published content appears from a public perspective, try accessing the TPAT’s public UI from a **clean browser session** — for example, using a private/incognito window or a browser where you are **not logged in as an administrator**. This allows you to see only the content that has been promoted to Production and is publicly accessible, just as a relying party or external system would.

***

Previous: [Authoring Trust Policy Content with a TPAT Authoring Template](Authoring-Trust-Policy-Content-with-a-TPAT-Authoring-Template)