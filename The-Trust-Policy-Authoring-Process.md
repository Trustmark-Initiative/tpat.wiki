> This page is part of the [TPAT User Guide](https://github.com/Trustmark-Initiative/tpat/wiki).

***

The [_Trust Policy Authoring Tool_](https://github.com/Trustmark-Initiative/tpat) (TPAT) is an open source software tool for developing, publishing, and managing information sharing _trust policy_ requirements using the _trustmark framework_. If you are the author of an information sharing trust policy, the TPAT can handle the tedious task of turning your trust policy content into _trustmark definitions (TDs)_ and _trust interoperability profiles (TIPs)_ that conform to the [_Trustmark Framework Technical Specification_ (TFTS)](https://trustmarkinitiative.org/specifications/trustmark-framework/). This page provides a high-level overview of the process that you will follow when authoring an information sharing trust policy.

## Useful Analogies: TPAT as a Trust Policy Compiler and Web Server

Before we discuss the process of authoring a trust policy, let's discuss the roles that the TPAT plays in the process using some simple analogies to concepts that you already know.

You can think of the TPAT as playing two roles in the trust policy authoring process: it is a [compiler](https://en.wikipedia.org/wiki/Compiler) and a [web server](https://en.wikipedia.org/wiki/Web_server) for information sharing trust policies.

### TPAT as a Compiler for Trust Policies

When you develop a software application, you write _source code_. When your code is ready to be compiled, the compiler will process it, checking it for syntax errors and other problems. If no errors are found, the compiler will generate an executable program that you can run on your computer. In many cases, the compiler will also link your program to existing libraries that perform various functions. The executable object is _machine-readable_, i.e., it conforms to a _data standard_ that allows it to be processed and interpreted reliably on a specific computer archiecture or within a specific runtime environment.

A software developer typically compiles the source code of an application many times during the development process, testing and improving the quality of the code in an iterative fashion. A compiler plays a critical role in the software development process, but _there are many things that a compiler cannot do_ for a software developer. For example, a compiler cannot tell the developer how an application should behave, or what features it should have. A compiler also cannot detect many types of semantic errors in an application. These creative tasks are beyond the scope of a compiler. They constitute the _art_ of software development.

When you develop an information sharing trust policy, the TPAT plays a role similar to that of a compiler. You can express your policy using a "source code" format that the TPAT understands. The TPAT can check your policy for syntax errors, and if no errors are found, it can generate artifacts that represent your policy in a standard machine-readable format. But it cannot _design_ or _develop_ the policy for you. That's your job! 🙂

### TPAT as a Web Server for Trust Policies

After your trust policy has been compiled into the trustmark framework's standard format, you will need to make it available online so that people and software tools can see it, read it, download it, and use it. The TPAT makes this easy to do by giving you the ability to "publish" your policy quickly and easily using its built-in web server. As long as your TPAT is [deployed](Deploying-a-TPAT) at a public-facing URL, others will be able to access it and view your policy.

## The Trust Policy Authoring Process: a High-Level Overview

Now that you have a better idea of how the TPAT fits into the trust policy authoring process, let's discuss this process.

If you want to develop an information sharing trust policy and publish it using the trustmark framework, you need to follow these basic steps.

### Step 1: Define the Use Cases

What information sharing use cases must your trust policy cover? For example, in the public safety (PS) community, you may need to support use cases such as the following:

- _Access to Criminal Justice Records on ``Named System`` by a Sworn Law Enforcement Officer from an Agency in ``Named State``_
- _Access to ``Named Chat Channel`` on ``Named Chat Application`` by a First Responder_
- _Access to Real-Time Police Vehicle Location Data on ``Named Mapping Application``_

> **TIP**: When identifying information sharing use cases for your organization, consider two basic use case categories:
>
> - Use cases in which your organization's systems or personnel will access systems and information provided by a partner organization
> - Use cases in which a partner organization's systems or personnel will access systems and information provided by your organization

### Step 2: Identify the Policy Requirements and Sources for Each Use Case

For each information sharing use case that you identified in the previous step, determine what policy requirements are applicable to it.  As a general rule, you should consider requirements in the following areas:

- _Organizational Legitimacy and Purpose_: type of agency, location of agency, etc.
- _Cybersecurity Controls_: confidentiality, integrity, availability, etc.
- _Identity Assurance_: user vetting, credential issuance, credential strength, etc.
- _Data Privacy_: notice, consent, etc.
- _Technical Interoperability_: required protocols, data standards, etc.
- _Access Control Rules_: fine-grained access rules based on attributes asserted about an individual

As you build the list of policy requirements for each use case, it is important that you keep track of the _policy source_ for each requirement. For example:

- U.S. government agencies typically must implement security controls based on [NIST Special Publication 800-53](https://nvd.nist.gov/800-53).
- Organizations in the U.S. that maintain or share criminal justice information (CJI) must comply with the [FBI Criminal Justice Information Services (CJIS) Security Policy](https://www.fbi.gov/services/cjis/cjis-security-policy-resource-center).
- Organizations in the U.S. that deal with _personal health information_ are subject to the [HIPAA Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/index.html) and the [HIPAA Privacy Rule](https://www.hhs.gov/hipaa/for-professionals/privacy/index.html).

### Step 3: Begin to Identify Existing Policy Components for Reuse

One of the cornerstone characteristics of the trustmark framework is that it promotes the reusability of trust policy fragments. Your trust policy can incorporate parts of other trust policies that were previously published by your organization, or by some other publisher. And as you will discover later in this user guide, building your trust policy from pre-existing components is easy to do.

For now, you should become familiar with existing trustmark framework trust policy content that you may be able to reuse in your trust policy. There are several resources online where you can find this content, including the following:

- [_Trustmark Initiative Content Library_](https://artifacts.trustmarkinitiative.org/lib/) – This is the most comprehensive library of trustmark framework trust policy content available today. It contains thousands of TDs and TIPs, and it includes requirements from a large number of well-known trust policy sources. For a complete list of policy sources that are represented in this library, please see [this page](https://trustmarkinitiative.org/policy-and-technical-sources/).
- [_SAFECOM/NCSWIC Repository of Public Safety ICAM Policy Guidance_](https://safecom.gtri.gatech.edu/artifacts/) – This library contains TDs and TIPs developed jointly by the [SAFECOM](https://www.cisa.gov/safecom) and [NCSWIC](https://www.cisa.gov/safecom/NCSWIC) communities for the benefit of the public safety community. It contains recommended trust policy profiles for various public safety information sharing use cases.

> **TIP**: Each URL in the above list is the location of a TPAT instance.

### Step 4: Develop Your Trust Policy Using a TPAT Authoring Template

If you have completed all of the prior steps on this page, then you are ready to begin writing your policy in the "source code" format that the TPAT can understand and process. That topic is covered on the next page of this user guide. Use the link below when you are ready to go there.

***

Previous: [Deploying a TPAT](Deploying-a-TPAT) | Next: [Authoring Trust Policy Content with a TPAT Authoring Template](Authoring-Trust-Policy-Content-with-a-TPAT-Authoring-Template)