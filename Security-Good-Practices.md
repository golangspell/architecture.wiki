Defining what are the Good Practices, in technology, usually refers to finding the best approach,
method or model to solve a common problem with the desired level of quality.

Before defining what would be the good practices to Secure Software Development it's necessary
to define what are the goals, what king of threat must be avoided.

Every single company have particularities that make them unique, so that is not possible to
define a general pattern that fits all of them. A fine tuned approach will be obtained with time, by
applying a continuous improvement process fed up by the knowledge acquired using the process
into the company. However, it doesn't make any sense to create everything from scratch, it is
wise to start from well defined and accepted references, even if from the beginning it is only
possible to apply a smaller subset of the references chosen.

The suggested reference for threats that must be avoided initially is based in the [OWASP Top 10 - 2017](https://owasp.org/www-project-top-ten/2017/). OWASP stands for Open Web Application Security Project, an
organization specialized in software security. OWASP provides recommendations based in the
information received from hundreds of institutions and individuals involved with security
management.

The original list of common threats that must be avoided are:

* A1:2017 – Injection
* A2:2017 – Broken Authentication
* A3:2017 - Sensitive Data Exposure
* A4:2017 - XML External Entities (XXE) [NEW]
* A5:2017 - Broken Access Control [Merged]
* A6:2017 – Security Misconfiguration
* A7:2017 – Cross-Site Scripting (XSS)
* A8:2017 - Insecure Deserialization [NEW, Community]
* A9:2017 - Using Components with Known Vulnerabilities
* A10:2017 - Insufficient Logging&Monitoring [NEW,Comm.]

Aiming to address these common threats with proactive actions during the project development
lifecycle, can be applied the guidelines recommended by OWASP in [OWASP Top 10 Proactive
Controls V3](https://owasp.org/www-project-proactive-controls/). The Top 10 Proactive Controls are defensive techniques to apply during the
development lifecycle to avoid risks described in OWASP Top 10.

The original list of defensive techniques can be observed following:

* [C1: Define Security Requirements](https://owasp.org/www-project-proactive-controls/v3/en/c1-security-requirements)
* [C2: Leverage Security Frameworks and Libraries](https://owasp.org/www-project-proactive-controls/v3/en/c2-leverage-security-frameworks-libraries)
* [C3: Secure Database Access](https://owasp-top-10-proactive-controls-2018.readthedocs.io/en/latest/c3-secure-database-access.html)
* [C4: Encode and Escape Data](https://owasp.org/www-project-proactive-controls/v3/en/c4-encode-escape-data)
* [C5: Validate All Inputs](https://owasp.org/www-project-proactive-controls/v3/en/c5-validate-inputs)
* [C6: Implement Digital Identity](https://owasp-top-10-proactive-controls-2018.readthedocs.io/en/latest/c6-implement-digital-identity.html)
* [C7: Enforce Access Controls](https://owasp.org/www-project-proactive-controls/v3/en/c7-enforce-access-controls)
* [C8: Protect Data Everywhere](https://owasp.org/www-project-proactive-controls/v3/en/c8-protect-data-everywhere)
* [C9: Implement Security Logging and Monitoring](https://owasp.org/www-project-proactive-controls/v3/en/c9-security-logging)
* [C10: Handle All Errors and Exceptions](https://owasp.org/www-project-proactive-controls/v3/en/c10-errors-exceptions)

# C1 Define Security Requirements - Targets
https://www.owasp.org/index.php/ASVS_V1_Architecture (Initial target - L2)
https://www.owasp.org/index.php/ASVS_V2_Authentication (Initial target - L1 + #2.20, #2.21,
#2.26, #2.29)
https://www.owasp.org/index.php/ASVS_V3_Session_Management (Initial target - L2)
https://www.owasp.org/index.php/ASVS_V4_Access_Control (Initial target - L2)
https://www.owasp.org/index.php/ASVS_V5_Input_validation_and_output_encoding (Initial
target - L1)
https://www.owasp.org/index.php/ASVS_V7_Cryptography (Ensure that access to keys is
managed in a secure way)
https://www.owasp.org/index.php/ASVS_V8_Error_Handling (Follow basic concepts)
https://www.owasp.org/index.php/ASVS_V9_Data_Protection (Follow basic concepts)
https://www.owasp.org/index.php/ASVS_V13_Malicious_Code (Follow basic concepts)
https://www.owasp.org/index.php/ASVS_V19_Configuration (Follow basic concepts)

# C2 Leverage Security Frameworks and Libraries - Tools
Sonarqube
GitLab SAST
(https://docs.gitlab.com/ee/ci/examples/sast.html, https://docs.gitlab.com/ee/user/project/merge_r
equests/sast.html)
GitLab Dependency Scanning
(https://docs.gitlab.com/ee/user/project/merge_requests/dependency_scanning.html)
TODO: Find / Develop a tool for security surveys (the tool must receive survey data and provide
security activities, as Security Stories, based on the survey data)

# C3 Secure Database Access - Recommendations
## Secure Queries
SQL Injection occurs when untrusted user input is dynamically added to a SQL query in an
insecure manner, often via basic string concatenation. SQL Injection is one of the most
dangerous application security risks. SQL Injection is easy to exploit and could lead to the entire
database being stolen, wiped, or modified. The application can even be used to run dangerous
commands against the operating system hosting your database, thereby giving an attacker a
foothold on your network.

In order to mitigate SQL injection, untrusted input should be prevented from being interpreted as
part of a SQL command. The best way to do this is with the programming technique known as
‘Query Parameterization’. This defense should be applied to SQL, OQL, as well as stored
procedure construction.

A good list of query parameterization examples in ASP , ColdFusion , C# , Delphi, .NET , Go ,
Java , Perl , PHP , PL/SQL , PostgreSQL, Python , R , Ruby and Scheme can be found at
http://bobby-tables.com and the OWASP Cheat Sheet on Query Parameterization.

### Caution on Query Parameterization
Certain locations in a database query are not parameterizable. These locations are different for
each database vendor. Be certain to do very careful exact-match validation or manual escaping
when confronting database query parameters that cannot be bound to a parameterized query.
Also, while the use of parameterized queries largely has a positive impact on performance,
certain parameterized queries in specific database implementations will affect performance
negatively. Be sure to test queries for performance; especially complex queries with extensive
like clause or text searching capabilities.

## Secure Configuration
Unfortunately, database management systems do not always ship in a “secure by default”
configuration. Care must be taken to ensure that the security controls available from the
Database Management System (DBMS) and hosting platform are enabled and properly
configured. There are standards, guides, and benchmarks available for most common DBMS.

## Secure Authentication
All access to the database should be properly authenticated. Authentication to the DBMS should
be accomplished in a secure manner. Authentication should take place only over a secure
channel. Credentials must be properly secured and available for use.

## Secure Communication
Most DBMS support a variety of communications methods (services, APIs, etc) - secure
(authenticated, encrypted) and insecure (unauthenticated or unencrypted). It is a good practice to
only use the secure communications options per the Protect Data Everywhere control.

# C5 Validate All Inputs - Recommendations
## Description
Input validation is a programming technique that ensures only properly formatted data may enter
a software system component.

## Client side and Server side Validation
Even if there is some client-side validation, there always must be in place a server-side validation
to avoid attacks being made directly to the server.

## Syntax and Semantic Validity
An application should check that data is both syntactically and semantically valid (in that order)
before using it in any way (including displaying it back to the user).
Syntax validity means that the data is in the form that is expected. For example, an application
may allow a user to select a four-digit “account ID” to perform some kind of operation. The
application should assume the user is entering a SQL injection payload, and should check that
the data entered by the user is exactly four digits in length, and consists only of numbers (in
addition to utilizing proper query parameterization).
Semantic validity includes only accepting input that is within an acceptable range for the given
application functionality and context. For example, a start date must be before an end date when
choosing date ranges.

## Challenges of Validating Serialized Data
Log security deserialization exceptions and failures, such as where the incoming type is not the
expected type, or the deserialization throws exceptions.

# C6 Implement Digital Identity - Recommendations
## Description
Digital Identity is the unique representation of a user (or other subject) as they engage in an
online transaction. Authentication is the process of verifying that an individual or entity is who
they claim to be. Session management is a process by which a server maintains the state of the
users authentication so that the user may continue to use the system without reauthenticating.
The NIST Special Publication 800-63B: Digital Identity Guidelines (Authentication and
Lifecycle Management provides solid guidance on implementing digital identity, authentication
and session management controls.

## Authentication Levels
NIST 800-63b describes three levels of a authentication assurance called a authentication
assurance level (AAL). AAL level 1 is reserved for lower-risk applications that do not contain
PII or other private data. At AAL level 1 only single-factor authentication is required, typically
through the use of a password.

## Level 1 : Passwords
Some activities are important to manage passwords properly. A password policy must be
defined, passwords must be stored securely and there must be a well defined process to reset
passwords.

### Password policy
Passwords should comply with the following requirements at the very least:

• be at least 8 characters in length if multi-factor authentication (MFA) and other controls
are also used. If MFA is not possible, this should be increased to at least 10 characters;
• all printing ASCII characters as well as the space character should be acceptable in
memorized secrets;
• encourage the use of long passwords and passphrases;
• remove complexity requirements as these have been found to be of limited effectiveness.
Instead, the adoption of MFA or longer password lengths is recommended;
• ensure that passwords used are not commonly used passwords that have been already
been leaked in a previous compromise. You may choose to block the top 1000 or 10000
most common passwords which meet the above length requirements and are found in
compromised password lists. The following link contains the most commonly found
passwords: https://github.com/danielmiessler/SecLists/tree/master/Passwords

### Implement Secure Password Recovery Mechanism
It is common for an application to have a mechanism for a user to gain access to their account in
the event they forget their password. A good design workflow for a password recovery feature
will use multi-factor authentication elements. For example, it may ask a security question -
something they know, and then send a generated token to a device - something they own.

### Implement Secure Password Storage
In order to provide strong authentication controls, an application must securely store user
credentials. All password must be encrypted so that if a credential (e.g., a password) is
compromised, the attacker does not immediately have access to this information.

## Level 2 : Multi-Factor Authentication
NIST 800-63b AAL level 2 is reserved for higher-risk applications that contain "self-asserted PII
or other personal information made available online." At AAL level 2 multi-factor authentication
is required including OTP or other forms of multi-factor implementation.
Multi-factor authentication (MFA) ensures that users are who they claim to be by requiring them
to identify themselves with a combination of:
• Something you know – password or PIN;
• Something you own – token or phone;
• Something you are – biometrics, such as a fingerprint;
Using passwords as a sole factor provides weak security. Multi-factor solutions provide a more
robust solution by requiring an attacker to acquire more than one element to authenticate with the
service.

It is worth noting that biometrics, when employed as a single factor of authentication, are not
considered acceptable secrets for digital authentication. They can be obtained online or by taking
a picture of someone with a camera phone (e.g., facial images) with or without their knowledge,
lifted from objects someone touches (e.g., latent fingerprints), or captured with high resolution
images (e.g., iris patterns). Biometrics must be used only as part of multifactor authentication

with a physical authenticator (something you own). For example, accessing a multi-factor one-
time password (OTP) device that will generate a one-time password that the user manually enters

for the verifier.

## Level 3 : Cryptographic Based Authentication
NIST 800-63b Authentication Assurance Level 3 (AAL3) is required when the impact of
compromised systems could lead to personal harm, significant financial loss, harm the public
interest or involve civil or criminal violations. AAL3 requires authentication that is "based on
proof of possession of a key through a cryptographic protocol." This type of authentication is
used to achieve the strongest level of authentication assurance. This is typically done though
hardware cryptographic modules.

### Session Management Guidelines
#### General guidelines
• Ensure that the session id is long, unique and random;
• The application should generate a new session or at least rotate the session id during
authentication and re-authentication;
• The application should implement an idle timeout after a period of inactivity and an
absolute maximum lifetime for each session, after which users must re-authenticate. The
length of the timeouts should be inversely proportional with the value of the data
protected;

#### Cookies guidelines
• When browser cookies are used as the mechanism for tracking the session of an
authenticated user, these should be accessible to a minimum set of domains and paths and
should be tagged to expire at, or soon after, the session’s validity period;
• The ‘secure’ flag should be set to ensure the transfer is done via secure channel only
(TLS);
• HttpOnly flag should be set to prevent the cookie from being accessed via JavaScript;
• Adding “samesite” attributes to cookies prevents some modern browsers from sending
cookies with cross-site requests and provides protection against cross-site request forgery
and information leakage attacks;

#### JWT - recommended
JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and
selfcontained way for securely transmitting information between parties as a JSON object. This
information can be verified and trusted because it is digitally signed. A JWT token is created
during authentication and is verified by the server (or servers) before any processing. However,
JWT's are often not saved by the server after initial creation. JWT's are typically created and then
handed to a client without being saved by the server in any way. The integrity of the token is
maintained through the use of digital signatures so a server can later verify that the JWT is still
valid and was not tampered with since its creation. This approach is both stateless and portable in
the way that client and server technologies can be different yet still interact.

# C7 Enforce Access Controls - Recommendations
## Description
Access Control (or Authorization) is the process of granting or denying specific requests from a
user, program, or process. Access control also involves the act of granting and revoking those
privileges.
It should be noted that authorization (verifying access to specific features or resources) is not
equivalent to authentication (verifying identity).

## Design Access Control Thoroughly Up Front
Access Control design may start simple but can often grow into a complex and feature-heavy
security control. When evaluating access control capability of software frameworks, ensure that
your access control functionality will allow for customization for your specific access control
feature need.

## Force All Requests to Go Through Access Control Checks
Ensure that all request go through some kind of access control verification layer. Technologies
like Java filters or other automatic request processing mechanisms are ideal programming
artifacts that will help ensure that all requests go through some kind of access control check

## Deny by Default
Deny by default is the principle that if a request is not specifically allowed, it is denied.

## Principle of Least Privilege
Ensure that all users, programs, or processes are only given as least or as little necessary access
as possible.

## Don't Hardcode Roles
Many application frameworks default to access control that is role based. It is common to find
application code that is filled with checks of this nature:

`if (user.hasRole("ADMIN")) || (user.hasRole("MANAGER")) {`
  `deleteAccount();`
`}`

Instead, please consider the following access control programming methodology:

`if (user.hasAccess("DELETE_ACCOUNT")) {`
`  deleteAccount();`
`}`

Attribute or feature-based access control checks of this nature are the starting point to building
well-designed and feature-rich access control systems. This type of programming also allows for
greater access control customization capability over time.

### Log All Access Control Events
All access control failures should be logged as these may be indicative of a malicious user
probing the application for vulnerabilities.

# C8 Protect Data Everywhere - Recommendations
## Description
Sensitive data such as passwords, credit card numbers, health records, personal information and
business secrets require extra protection, particularly if that data falls under privacy laws (EU's
General Data Protection Regulation GDPR), financial data protection rules such as PCI Data
Security Standard (PCI DSS) or other regulations.

Attackers can steal data from web and webservice applications in a number of ways. For
example, if sensitive information in sent over the internet without communications security, then
an attacker on a shared wireless connection could see and steal another user’s data. Also, an
attacker could use SQL Injection to steal passwords and other credentials from an applications
database and expose that information to the public.

## Data Classification
It's critical to classify data in your system and determine which level of sensitivity each piece of
data belongs to. Each data category can then be mapped to protection rules necessary for each
level of sensitivity. For example, public marketing information that is not sensitive may be

categorized as public data which is ok to place on the public website. Credit card numbers may
be classified as private user data which may need to be encrypted while stored or in transit.

## Encrypting Data in Transit
When transmitting sensitive data over any network, end-to-end communications security (or
encryption-in-transit) of some kind should be considered. TLS is by far the most common and
widely supported cryptographic protocol for communications security. It is used by many types
of applications (web, webservice, mobile) to communicate over a network in a secure fashion.
TLS must be properly configured in a variety of ways in order to properly defend secure
communications.

The primary benefit of transport layer security is the protection of web application data from
unauthorized disclosure and modification when it is transmitted between clients (web browsers)
and the web application server, and between the web application server and back end and other
non-browser based enterprise components.

## Encrypting Data at Rest
The first rule of sensitive data management is to avoid storing sensitive data whenever it is
possible. If you must store sensitive data then make sure it's cryptographically protected in some
way to avoid unauthorized disclosure and modification.

Cryptography (or crypto) is one of the more advanced topics of information security, and one
whose understanding requires the most schooling and experience. It is difficult to get right
because there are many approaches to encryption, each with advantages and disadvantages that
need to be thoroughly understood by web solution architects and developers. In addition, serious
cryptography research is typically based in advanced mathematics and number theory, providing
a serious barrier to entry.

Instead of building cryptographic capability from scratch, it is strongly recommended that peer
reviewed and open solutions be used, such as the Google Tink project, Libsodium, and secure
storage capability built into many software frameworks and cloud services.

## Mobile Application: Secure Local Storage
Mobile applications are at particular risk of data leakage because mobile devices are regularly
lost or stolen yet contain sensitive data.

As a general rule, only the minimum data required should be stored on the mobile device. But if
you must store sensitive data on a mobile device, then sensitive data should be stored within each
mobile operating systems specific data storage directory. On Android this will be the Android
keystore and on iOS this will be the iOS keychain.

## Key Lifecycle
Secret keys are used in applications number of sensitive functions. For example, secret keys can
be used to to sign JWTs, protect credit cards, provide various forms of authentication as well as
facilitation other sensitive security features. In managing keys, a number of rules should be
followed including:
• Ensure that any secret key is protected from unauthorized access;
• Store keys in a proper secrets vault as described below;
• Use independent keys when multiple keys are required;
• Build support for changing algorithms and keys when needed;
• Build application features to handle a key rotation;

## Application Secrets Management
Applications contain numerous "secrets" that are needed for security operations. These include
certificates, SQL connection passwords, third party service account credentials, passwords, SSH
keys, encryption keys and more. The unauthorized disclosure or modification of these secrets
could lead to complete system compromise. In managing application secrets, consider the
following.
• Don’t store secrets in code, config files or pass them through environment variables. Use
tools like GitRob or TruffleHog to scan code repos for secrets.
• Keep keys and your other application-level secrets in a secrets vault like KeyWhiz or
Hashicorp’s Vault project or Amazon KMS to provide secure storage and access to
application-level secrets at run-time.

# C9 Implement Security Logging and Monitoring - Recommendations
## Description

Logging is a concept that most developers already use for debugging and diagnostic purposes.
Security logging is an equally basic concept: to log security information during the runtime
operation of an application. Monitoring is the live review of application and security logs using
various forms of automation. The same tools and patterns can be used for operations, debugging
and security purposes.

## Benefits of Security Logging
Security logging can be used for:
• Feeding intrusion detection systems;
• Forensic analysis and investigations;
• Satisfying regulatory compliance requirements;

## Security Logging Implementation
The following is a list of security logging implementation best practices.
• Follow a common logging format and approach within the system and across systems of
an organization. An example of a common logging framework is the Apache Logging
Services which helps provide logging consistency between Java, PHP, .NET, and C++
applications;
• Do not log too much or too little. For example, make sure to always log the timestamp
and identifying information including the source IP and user-id, but be careful not to log
private or confidential data;
• Pay close attention to time syncing across nodes to ensure that timestamps are consistent;

## Logging for Intrusion Detection and Response
Use logging to identify activity that indicates that a user is behaving maliciously. Potentially
malicious activity to log includes:
• Submitted data that is outside of an expected numeric range;
• Submitted data that involves changes to data that should not be modifiable (select list,
checkbox or other limited entry component);
• Requests that violate server-side access control rules;
When your application encounters such activity, your application should at the very least log the
activity and mark it as a high severity issue. Ideally, your application should also respond to a

possible identified attack, by for example invalidating the user’s session and locking the user's
account. The response mechanisms allows the software to react in realtime to possible identified
attacks.

## Secure Logging Design
Logging solutions must be built and managed in a secure way. Secure Logging design may
include the following:
• Encode and validate any dangerous characters before logging to prevent log injection or
log forging attacks;
• Do not log sensitive information. For example, do not log password, session ID, credit
cards, or social security numbers;
• Protect log integrity. An attacker may attempt to tamper with the logs. Therefore, the
permission of log files and log changes audit should be considered;
• Forward logs from distributed systems to a central, secure logging service. This will sure
log data cannot be lost if one node is compromised. This also allows for centralized
monitoring.

# C10 Handle All Errors and Exceptions - Recommendations
## Description
Exception handling is a programming concept that allows an application to respond to different
error states (like network down, or database connection failed, etc) in various ways.

Handling exceptions and errors correctly is critical to making your code reliable and secure.

Error and exception handling occurs in all areas of an application including critical business
logic as well as security features and framework code.

Error handling is also important from an intrusion detection perspective. Certain attacks against
your application may trigger errors which can help detect attacks in progress.

## Error Handling Mistakes

Researchers at the University of Toronto have found that even small mistakes in error handling
or forgetting to handle errors can lead to catastrophic failures in distributed systems.

Mistakes in error handling can lead to different kinds of security vulnerabilities.
• Information leakage: Leaking sensitive information in error messages can unintentionally
help attackers. For example, an error that returns a stack trace or other internal error
details can provide an attacker with information about your environment. Even small
differences in handling different error conditions (e.g., returning "invalid user" or "invalid
password" on authentication errors) can provide valuable clues to attackers. As described
above, be sure to log error details for forensics and debugging purposes, but don’t expose
this information, especially to an external client;
• TLS bypass: The Apple goto "fail bug" was a control-flow error in error handling code
that lead to a complete compromise of TLS connections on apple systems;
• DOS: A lack of basic error handling can lead to system shutdown. This is usually a fairly
easy vulnerability for attackers to exploit. Other error handling problems could lead to
increased usage of CPU or disk in ways that could degrade the system.

## Positive Advice
• Ensure that all unexpected behavior is correctly handled inside the application;
• Ensure that error messages displayed to users do not leak critical data, but are still
verbose enough to enable the proper user response;
• Ensure that exceptions are logged in a way that gives enough information for support,
QA, forensics or incident response teams to understand the problem;
• Carefully test and verify error handling code.