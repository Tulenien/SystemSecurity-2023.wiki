This module allows new users registration, authentication and authorization in the system. Model consists of Authentication Controller and Validator, Spring Security Configuration, Authentication Provider.

Except for general precautions described in the system, this module is vulnerable to Spoofing type of attacks. Other vulnerability is user input.

| STRIDE | Threat | Mitigation |
| -------- | ------- | ------- |
| Spoofing | [Broken authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/) | Protect the sensible endpoints by using role system and required authorization | Protect the sensible endpoints by using role system and required authorization |
| | | Use authentication timeout and force the idle user out of the system |
| | | Restrict access of company workers to the parts of the application they are not currently working with and production data |
| | | Implement two-step authentication |
| | | Implement weak-password check |
| | | Implement account lockout/captcha mechanisms to prevent brute force attacks |
| | | API-keys should not be used for user authentication |
