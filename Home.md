# Analysis of Software System using STRIDE approach

The STRIDE model is a threat modelling framework that helps identify different types of security threats. The acronym STRIDE stands for Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege categorizing all types of security threats to the application based on the aim of the attackers. Utilizing this approach we get to decompose the system into separate model, determine the threats and choose the ways of the mitigation of discovered attacks.

The following list contains links to the analysis of the modules the software system consists of:

- 
-
-
...

## System design

The purpose of the system in question is to create a dynamic and mutually beneficial ecosystem where users can actively contribute to and support the ongoing development of a project by purchasing digital content. That requires integration with Banking API's and raises security issues.

System is decomposed into different modules - microservices, where each one is organized around its limited business domain. Each microservice is owned by one of the development teams and loosely couples with other modules. It allows independent changes and increases reliability of the application.

## General analysis

| STRIDE | Threat | Mitigation |
| -------- | ------- | ------- |
| Spoofing | Cross-Site Scripting (XSS) | Use Cross Site Origin Policy (CORS) handling in Spring Security configuration |
| | | Continuously update information about the integrated service status and stop the operation if it appears to be out of order |
| | | Use https protocol |
| | Cross-Site Request Forgery | Do not allow complex data types input |
| | | Validate input with the instruments available with Spring Security |
| | | Validate input with the company developed instruments |
| | | Use fuzzing testing to prevent unexpected behavior induced by user-input |
| | [Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)  | Protect the sensible endpoints by using role system and required authorization | Implement a proper authorization mechanism that relies on the user policies and hierarchy |
| | | Use the authorization mechanism to check if the logged-in user has access to perform the requested action on the record in every function that uses an input from the client to access a record in the database |
| | | Write tests to evaluate the vulnerability of the authorization mechanism |
| | | Prefer the use of random and unpredictable values as GUIDs for records' IDs |
| | [Broken authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/) | Protect the sensible endpoints by using role system and required authorization | Protect the sensible endpoints by using role system and required authorization |
| | | Use authentication timeout and force the idle user out of the system |
| | | Restrict access of company workers to the parts of the application they are not currently working with and production data |
| | | Implement two-step authentication |
| | | Implement weak-password check |
| | | Implement account lockout/captcha mechanisms to prevent brute force attacks |
| | | API-keys should not be used for user authentication |
| | Phishing | Instruct users of the website of the official communication channels and declare other sources untrustworthy |
| | Social Engineering | Instruct users of the website of the sensible information which has never to be shared with anybody else |
| | | Use SDL practices to eliminate possibility of the development team or managers sharing sensible information with third-parties |
| | | Always store any of the operations and their statuses in a logging system |
| Tampering | SQL injections | Used database prepared stored procedures instead of SQL query with parameters |
| | | Use prepared statements instead of queries in Spring Service |
| | | Use object-oriented database access |
| | | Implement database modification permissions |
| | Server-side request forgery (SSRF) XXE | Explicitly disable XXE processing |
| | | Do not use affected versions of Spring OXM and Spring MVC (Update Spring Framework 3.2.8+ or 4.0.2+) |
| | Path Traversal | Prefer to use system calls without user input |
| | | Use indexes rather than actual portions of file names when templating or using language files |
| Information disclosure | XXE data disclosure | Explicitly disable XXE processing |
| | System mapping | Do not expose all the information about errors or logs|
| | | Analyze the possible breaches with the automated tools which search for unusual spikes of performance |
| | [Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) | Verify that user always has access to the object's exposed properties |
| | | Avoid using generic methods to get data |
| | | Avoid directly passing user input into code variables, internal objects and object properties |
| | | Allow changes only to object properties exposed to client |
| | | Use minimal data according to functional requirements of endpoint |
| Denial of Service | [Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) | Control the use of the machine resources |
| | | Introduce special limits on some endpoints |
| | | Restrict number of records returned from one request |
| | | Configure limits for integrations |
| Elevation of Privilege | Broken Function Level Authorization | |
| | | |
| | | |
| | | |