# Store Module

This module allows user to access website store and purchase digital content with use of the Bank API. It uses Spring framework, Postgres database and is deployed in Docker container, connected to the private network with other microservices.


| STRIDE | Threat | Mitigation |
| -------- | ------- | ------- |
| Information disclosure | XXE data disclosure | Explicitly disable XXE processing |
| | [Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/) | Identify the business flows that might harm the business if they are excessively used |
| | | Use SDL and determine business risks on the planning stage of development |
| | | Detect non-human patterns with timestamps |
| | | Block well-known proxies |
| | | Introduce IP block mechanism (add in Terms of Service) |
| | [Security Misconfiguration](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/) | Ensure that all API communications from the client to the API server and any downstream/upstream components happen over an encrypted communication channel (TLS), regardless of whether it is an internal or public-facing API |
| | | Be specific about which HTTP verbs each API can be accessed by: all other HTTP verbs should be disabled |
| | | Where applicable, define and enforce all API response payload schemas, including error responses |
| | [Improper Inventory Management](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) |  Inventory all API hosts and document important aspects of them |
| | | Inventory integrated services and document important aspects such as their role in the system, what data is exchanged (data flow), and their sensitivity |
| | | Avoid using production data with non-production API deployments. If this is unavoidable, these endpoints should get the same security treatment as the production ones |
| | | When newer versions of APIs include security improvements, perform a risk analysis to inform the mitigation actions required for the older versions |
| | [Unsafe Consumption of API's](https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/) | Ensure all API interactions happen over a secure communication channel (TLS) |
| | | Always validate and properly sanitize data received from integrated APIs before using it |
| | | Maintain an allow-list of well-known locations integrated APIs may redirect yours to |

| STRIDE | Threat | Mitigation |
| -------- | ------- | ------- |
| Denial of Service | [Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) | Control the use of the machine resources |
| | | Introduce special limits on some endpoints |
| | | Restrict number of records returned from one request |
| | | Configure limits for integrations |