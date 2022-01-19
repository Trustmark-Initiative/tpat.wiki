> This page is part of the [TPAT User Guide](https://github.com/Trustmark-Initiative/tpat/wiki).

***

> **NOTE**: This page is under active development. You probably will not find it very useful yet. For now, please refer to the [TPAT Authoring Guidance](https://github.com/Trustmark-Initiative/tpat/wiki/resources/tpat-authoring-guidance.xlsx), which should provide sufficient technical detail to help you develop TDs and TIPs.

## The TPAT Authoring Template

A _TPAT Authoring Template_ is an Excel spreadsheet that has a predefined structure with specific named tabs and specific named columns within those tabs.

Here is a basic authoring template [TODO], and here is a sample policy source file that was created with the template [TODO].

As we discussed previously, you can think of the policy source file as the source code for your TDs and TIPs, and think of the TPAT as the compiler that creates TDs and TIPs from your source code.

### The _TDs_ Tab

- [TODO]

### The _TIPs_ Tab

- [TODO]

### The _Terms_ Tab

- [TODO]

### The _Keywords_ Tab (?)

- [TODO]

### The _Sources_ Tab (?)

- [TODO]

## Benefits of Excel Files as the TPAT Policy Source Format

[TODO]

1. We gain all the features of Excel for policy authoring.
1. Policy source files are easy to pass around among co-authors via email or other file sharing methods.
1. Other benefits? [TODO]

## How to Author a Trustmark Definition

- [TODO]

### The Basic Structure of a TD

- [TODO]

### Required TD Fields

- [TODO]
- [TODO]
- [TODO]

### Optional TD Fields

- [TODO]
- [TODO]
- [TODO]

### Setting TD Defaults in the TPAT

- [TODO]

## How to Author a Trust Interoperability Profile

### Required TIP Fields

- [TODO]
- [TODO]
- [TODO]

### Optional TIP Fields

- [TODO]
- [TODO]
- [TODO]

### Setting TIP Defaults in the TPAT

- [TODO]

## Authoring Multiple Artifacts in One Policy Source File

Generally, it's one line per artifact, except when you have…

- …multiple conformance criteria (TODO: explain it)
- …multiple assessment steps for a conformance criterion (TODO: explain it)
- …multiple evidence requirements for an assessment step (TODO: explain it)

## Exploiting the Power of Excel in the Authoring Process

When the TPAT processes a source file, it ignores all tabs other than [fill in details], and it within those tabs, it ignores all columns other than [fill in details].

Your policy source files can therefore include any other info you may want to include for the purpose of managing your authoring process.

One caveat: within the columns that the TPAT recognizes, your values MUST be explicit; they can NOT be formula-based. The TPAT reads the literal content of each cell in the Excel file. It does NOT compute the value of each cell based on formulas in the cell.

## Recommendations and Best Practices for Writing TDs and TIPs

TODO: Cover the "soft" guidelines and heuristics for how to do it "well".

## Links to TPAT Authoring Templates

TODO: Make more templates, post them online, and link to them with descriptions

## Links to Sample TPAT Policy Sources

TODO: Post some samples online and link to them with descriptions.

***

Previous: [The Trust Policy Authoring Process](The-Trust-Policy-Authoring-Process) | Next: [Importing, Publishing, and Managing Trust Policy Content](Importing,-Publishing,-and-Managing-Trust-Policy-Content)