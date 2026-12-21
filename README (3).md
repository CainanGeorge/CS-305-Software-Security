# CS 305 Software Security – Artemis Financial

This repository contains my **Practices for Secure Software Report** for Artemis Financial from CS 305 Project Two.

## Client and Software Requirements

The client was Artemis Financial, a consulting company that creates individualized financial plans covering savings, retirement, investments, and insurance. The company wanted to modernize its operations and protect its client data and financial information. It asked for a file verification step, in the form of a checksum, so data transferred through its web application could be verified. It also wanted its existing Spring Boot RESTful web application refactored to use secure communications and current software security practices.

## Finding Vulnerabilities and the Value of Secure Coding

I did well at combining a manual code review with automated static testing. In my manual review, I found problems such as hard-coded database credentials, unvalidated input, unrestricted HTTP methods, poor error handling, and no HTTPS. I then used the OWASP Dependency-Check tool to find known vulnerabilities in third-party libraries, including outdated versions of Spring, Tomcat, Jackson, and Bouncy Castle.

Coding securely is important because a single weakness can expose sensitive data to attackers. For a financial company, a breach can lead to identity theft for customers, financial losses, legal penalties under laws like the Gramm-Leach-Bliley Act, and lasting damage to the company's reputation. Software security protects a company's customers, its trust, and its bottom line, and fixing problems during development costs far less than responding to an attack.

## Challenging and Helpful Parts of the Vulnerability Assessment

The most challenging part was interpreting the dependency-check report. The scan returned hundreds of CVEs, and I had to research them on the National Vulnerability Database to separate real vulnerabilities from false positives, such as libraries matched to the wrong CPE or CVEs disputed by the vendor. The most helpful part was the vulnerability assessment process flow diagram, which gave me a clear structure for deciding which areas of security, such as input validation, APIs, cryptography, and client/server, applied to the application.

## Increasing Layers of Security

I added security in layers. I implemented a SHA-256 checksum to verify data integrity and generated a self-signed certificate with the Java Keytool. I converted the application from HTTP to HTTPS, limited it to TLS 1.2 and 1.3, restricted the endpoint to GET requests, encoded output to prevent cross-site scripting, and handled errors without leaking details to users. In the future, I would keep using the vulnerability assessment process flow diagram along with OWASP Dependency-Check, the NVD, and the OWASP Top 10 to assess vulnerabilities. I would prioritize fixes by CVSS severity and the CISA Known Exploited Vulnerabilities list.

## Making Sure the Code Was Functional and Secure

To make sure the application worked, I ran the refactored code in Eclipse and confirmed the server started without errors. I then opened https://localhost:8443/hash to confirm the page loaded over HTTPS and returned the correct checksum. To check that I didn't introduce new vulnerabilities, I ran the dependency-check tool again after refactoring and compared the results to the original scan. My changes only used built-in Java and Spring classes, so no new vulnerable libraries were added. I also used a suppression file to document and hide confirmed false positives so the report focused on real risks.

## Helpful Resources, Tools, and Practices

- **OWASP Dependency-Check** (Maven plug-in) for static testing of third-party libraries
- **National Vulnerability Database (NVD)** and **CVE** records for researching vulnerabilities
- **Java Keytool** for generating certificates and keystores
- **Java Security Standard Algorithm Names** and **MessageDigest** for choosing and using secure algorithms
- **Spring Boot** SSL configuration for enabling HTTPS
- Secure coding practices such as input validation, output encoding, least privilege, keeping secrets out of code, and handling errors safely

## What I Would Show Future Employers

I would show employers my Practices for Secure Software Report. It demonstrates that I can perform a vulnerability assessment, use static testing tools, interpret and filter results, and refactor a real web application to add encryption, a checksum, and HTTPS. It shows that I treat security as part of the whole development life cycle, which is valuable for any team practicing DevSecOps.
