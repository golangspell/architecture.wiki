With the advent of agile development methodologies, several companies have developed
consistent processes to deliver software with high productivity and performance. However, often
the security processes used are not so efficient, which can lead to the production of software
presenting vulnerabilities that can be exploited by malicious agents.

Security issues can culminate in serious damages to the companies, like economic losses,
damage the company image and in more extreme cases even it can cause corporate bankruptcy.

The Software Development Lifecycle is composed by the phases applyied iteratively during the
software development in order to deliver working software.

Security is intrinsically connected with people and processes, like all the other aspects of the
development process, so that it is crucial to keep this in mind while creating a security process.
That is why creating an external security process is not an effective approach. Instead of that, it
is more efficient to embbed the security phases, concepts and activities in the Software
Development Lifecycle, creating a Secure Software Development Lifecycle.

In order to create a Secure Software Development Lifecycle it is important to put into the
company's DNA risk-based thinking and processes. The infrastructure ecosystem, the technology
stack selection, the development planning and the daily activities must include security.

As can be expected, adding the security activities in the Software Development Lifecycle will
increase the quantity of activities needed to deliver working software. In the other hand, the
artifact delivered is not just working software, but secure working software.

There are two important recommendations to apply in order to reduce the overhead decurrent of
having a proper secure process. The first one is to automate processes whenever it is possible,
what brings an inherent benefit that is ensuring that the security process will be executed in the
same fashion in every delivery. The second recommendation is only build detailed threat analysis
for artifacts with high associated risks and / or not built applying the company's standardized
secure frameworks (e.g.: third part software).

The automated process to verify the security aspects can be done taking advantage of tools like
SonarQube and Gitlab Static Application Security Testing (SAST).

The threat analysis can be done based in Security Stories, created specially to address the
scenarios covered by specific User Stories. A simple survey that does light-weight threat
modeling can be used to generate Security Stories. A simple skeleton that could be used in a
security survey could be:
* Module / Microservice name
* Features (link to User Stories)
* Language and Platform
    1. Programming language (e.g.: Java, PHP)
    1. Technology / Platform (e.g.: Laravel, Spring Cloud, .NET Core, React, Android,
IOS)
    1. Data storage
* Related Modules / Microservices
* Infrastructure
    1. Data Center / Cloud
    1. External / Internal network access
    1. Protocols
* Compliance Requirements (e.g.: GDPR, SOX)
* Development / Test Tools
* Sensitive data
* Users and Roles

Based in the survey data it is possible to provide standard security recommendations like
software versions, encryption, kinds of testing, security evaluation tools.

Aiming to get deeper in the security process, there are some general information regarding
[Security Good Practices](https://github.com/golangspell/architecture/wiki/Security-Good-Practices) that can be used as a reference in order to find out concepts that can be
used to let the software development aligned with the best practices to deliver secure software.

In [Security Measures](https://github.com/golangspell/architecture/wiki/Security-Measures) can be found the initial security measures that must be
implemented in order to avoid the main threats selected in the security analysis.