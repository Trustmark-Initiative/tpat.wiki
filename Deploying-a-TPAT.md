
> This page is part of the [TPAT User Guide](https://github.com/Trustmark-Initiative/tpat/wiki).

***

The [_Trust Policy Authoring Tool_ (TPAT)](https://github.com/Trustmark-Initiative/tpat) is a web-based software tool for authoring and publishing trust policies using the trustmark framework. It supports use cases in _Information Sharing & Safeguarding_ (IS&S), _Federated Identity, Credential, and Access Management_ (Federated ICAM), and any other domain where trustworthy digital interaction depends on formalized policy conformance.

You can deploy an instance of the TPAT at a public-facing location so that your information sharing partners can view and download your published policies. You can also deploy a TPAT for personal, non-public use on a workstation or laptop.

There are two basic ways to deploy the TPAT software.

---

## Deploying a TPAT the Easy Way Using Docker

The recommended method for deploying a TPAT instance is to use the [Trustmark Tools Deployer](https://github.com/Trustmark-Initiative/trustmark-tools-deploy), which includes configuration templates and Docker-based automation for setting up the full trustmark tool suite, including the TPAT.

To use this option, you must have [Docker](https://www.docker.com/) installed. See the [Docker installation guide](https://docs.docker.com/get-docker/) for assistance.

This deployment method is actively supported and suitable for many scenarios:
- Public-facing TPAT instances used to publish official policy content
- Local development or authoring environments on laptops
- Testing and staging environments for trust policy review

Refer to the [Trustmark Tools Deployer Tutorial](https://github.com/Trustmark-Initiative/trustmark-tools-deploy/wiki) for detailed configuration steps.

---

## Deploying a TPAT Manually from Source (Advanced)

You may also choose to deploy the TPAT directly from [source code](https://github.com/Trustmark-Initiative/tpat), but this option requires in-depth knowledge of enterprise Java deployments and system integration.

To do this, you must:
- Install and manage a [Java runtime environment](https://openjdk.org/) (e.g., [Eclipse Adoptium](https://adoptium.net/))
- Deploy the TPAT WAR file to an application server such as [Apache Tomcat](https://tomcat.apache.org/)
- Set up a back-end database such as [PostgreSQL](https://www.postgresql.org/)
- Configure [OpenID Connect (OIDC)](https://openid.net/connect/) login and [OAuth 2.0](https://oauth.net/2/) API access control (optional but supported)
- Customize the `application.properties` file with your local settings

This path is only recommended for advanced implementers who require custom deployment topologies or full control over the hosting environment.

---

## Verifying a Successful Deployment

Once deployment is complete, you should be able to access the TPAT web interface through a browser at the URL and port you configured. The TPAT UI should load successfully and display the home screen, even if no trust policy artifacts (TDs or TIPs) have been published yet.

If the TPAT is configured to use OpenID Connect for administrator login or OAuth-based API protection, verify those authentication workflows as part of your deployment test.

---

## Next Steps

Once your TPAT instance is running, proceed to the next page to learn more about [The Trust Policy Authoring Process](The-Trust-Policy-Authoring-Process) and how to begin publishing trust policy content.

***

Previous: [Trustmark Framework Background and Basic Concepts](Trustmark-Framework-Background-and-Basic-Concepts) | Next: [The Trust Policy Authoring Process](The-Trust-Policy-Authoring-Process)
