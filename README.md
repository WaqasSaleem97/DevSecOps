# DevSecOps Labs

Hands-on labs for adding security checks to a release pipeline.

- [Lab 1: Application Vulnerability Scanning in GitLab CI](Labs/Lab01/README.md)
- [Lab 2: Vulnerability Management and Remediation](Labs/Lab02/README.md)
- [Lab 3: Software Composition Analysis with Retire.js](Labs/Lab03/README.md)

Complete Lab 1 first. Lab 2 builds on the same GitLab pipeline: save scan reports, triage findings in DefectDojo, automate report imports, and verify fixes. Lab 3 adds dependency scanning with Retire.js and traces findings to a compatible fix.

The labs contain all commands and code inline. Make the CI changes in your own private GitLab project using a runner you are authorized to use. Use only the synthetic fixtures documented in the labs.
