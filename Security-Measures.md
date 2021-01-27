In the sections Architecture - Secure Software Development Lifecycle and Architecture -
Security Good Practices, can be found some security concepts, known threats and proactive
actions aimed for protection.
Once the basics are reached, the next step is to implement security activities iteratively, starting
with a minimum set and evolving to a more comprehensive group.
Here can be found the set of security measures that must be implemented in order to begin
applying the Secure Software Development Lifecycle. 

List of Threats addressed:

* Injection
* Broken authentication
* Sensitive Data Exposure
* XXE External Entities
* Broken Access Control
* Security Misconfiguration
* Insufficient Logging and Monitoring
* Using Components with known Vulnerabilities
* Cross-Site Scripting (XSS)
* Insecure Deserialization


***

The standard adopted to present the security measures is:


* ## Threat: [Threat name]

Security Measures to prevent:

* [List of measures to prevent the threat]


* Current adoption status:
* [Solved (by frameworks / security tools) / Must be applied (human actions needed)]

***




Following will be presented the specific measures for the known threads: 





* ## Threat: Injection
Security Measures to prevent:
* Always use parameterized queries to avoid code injection;

* Current adoption status:
* Must be applied



* ## Threat: Broken authentication
Security Measures to prevent:
* Never to deploy with default credentials;
* Follow the Rakuten Global password standards for defining passwords;
* Use generic error messages for authentication;
* Do not expose Session IDs in URLs and store them securely;
* Whenever is possible add captchas to authentication processes;
* Multi-factor authentication for very critical applications;

* Current adoption status:
* Must be applied



* ## Threat: Sensitive Data Exposure
Security Measures to prevent:
* Always use HTTPS for API communication;
* Don’t store sensitive data unnecessarily;
* Encrypt all sensitive data;
* Store passwords using strong adaptive and salted hashing functions with a work factor
(delay factor), such as Argon2, scrypt, bcrypt, or PBKDF2;
* Data must be classified (public, sensitive...) and be protected according to the
classification;
* Disable caching for responses containing sensitive data;

* Current adoption status:
* Must be applied



* ## Threat: XXE External Entities
Security Measures to prevent:
* Preferably avoid using XML for integration, use JSON instead;

* Current adoption status:
* Must be applied



* ## Threat: Broken Access Control
Security Measures to prevent:
* Every verification must be done in the server-side;
* All API must be private by default, deny by default, enforce record ownership, rather
than accepting that the user can create, read, update, or delete any record;

* Current adoption status:
* Must be applied



* ## Threat: Security Misconfiguration
Security Measures to prevent:
* Automate deployment process;
* Use templates for application creation;
* Do not return stack trace information in exception treatment containing sensitive data;
* Create a version upgrade process;

* Current adoption status:
* Must be applied



* ## Threat: Insufficient Logging and Monitoring

Security Measures to prevent:
* Establish effective monitoring and alerting so that suspicious activities are detected and
responded to in a timely fashion;

* Current adoption status:
* Must be applied



* ## Threat: Using Components with known Vulnerabilities
Security Measures to prevent:
* Implement a patch management process to:

** Remove unused dependencies;
** Continuously inventory the versions of both client-side and server-side
components (e.g. frameworks libraries) and their dependencies using tools like
versions DependencyCheck, retire.js etc.
** Subscribe to email alerts for security vulnerabilities related to components you
use;
** Only obtain components from official sources over secure links. Prefer signed
packages to reduce the chance of including a modified malicious component;
** Continuously monitor sources like CVE and NVD for vulnerabilities in the
components. Use software composition analysis tools to automate the process;
** Monitor for libraries and components that are unmaintained or do not create
security patches for older versions. If patching is not possible consider deploying
a virtual patch to monitor detect or protect against the discovered issue.


* Current adoption status:
* Must be applied



* ## Threat: Cross-Site Scripting (XSS)
Security Measures to prevent:
* Handled by modern front-end frameworks;

* Current adoption status:
* Solved



* ## Threat: Insecure Deserialization
Security Measures to prevent:
* All communications are made using JSON;

* Current adoption status:
* Solved