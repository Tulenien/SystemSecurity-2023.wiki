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