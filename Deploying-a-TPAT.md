
> This page is part of the [TPAT User Guide](https://github.com/Trustmark-Initiative/tpat/wiki).

***

The [_Trust Policy Authoring Tool_ (TPAT)](https://github.com/Trustmark-Initiative/tpat) is a web-based software tool for authoring and publishing trust policies using the trustmark framework. It supports use cases in _Information Sharing & Safeguarding_ (IS&S), _Federated Identity, Credential, and Access Management_ (Federated ICAM), and any other domain where trustworthy digital interaction depends on formalized policy conformance.

You can deploy an instance of the TPAT at a public-facing location, so that your information sharing partners can view and download your published policies. You can also deploy a TPAT for personal, non-public use on a workstation or laptop.

There are two basic ways to deploy the TPAT software.

### Deploying a TPAT the Hard Way from Source Code

You can deploy a TPAT instance directly from the [TPAT source code](https://github.com/Trustmark-Initiative/tpat), but this option requires expertise in setting up a Java runtime environment, deploying a web server, and configuring a back-end database. In other words, it can be done, but it is not easy.

If you pursue this option, you will need to configure components such as a database, application properties, and OAuth client credentials manually. We do not provide detailed instructions for this deployment method, since there is no single "best" way to do it — and we assume that anybody who chooses this path has the system administration expertise to tailor the deployment to their environment.

### Deploying a TPAT the Easy Way Using Docker

A much easier and more reliable option is to deploy a TPAT using the [Trustmark Tools Deployer](https://github.com/Trustmark-Initiative/trustmark-tools-deploy). It enables you to deploy a TPAT in just a few steps using the [Docker](https://www.docker.com/) virtualization platform.

To use this option, you must have Docker installed on your system. See the [Docker documentation](https://docs.docker.com/get-docker/) for installation instructions.

We recommend this option for most users. It is the most actively supported deployment method and is suitable for a wide range of use cases — from standing up a public-facing TPAT in a data center to running a private, local instance on a laptop. Please see the [Trustmark Tools Deployer Tutorial](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki) for step-by-step instructions.

***

Previous: [Trustmark Framework Background and Basic Concepts](Trustmark-Framework-Background-and-Basic-Concepts) | Next: [The Trust Policy Authoring Process](The-Trust-Policy-Authoring-Process)
