Taxonomy of faults in microservice systems and their association with non-functional attributes. 

| Fault ID | Fault Description | Silva et al. Sub-Category | Fault | Characteristic |
|----------|------------------|---------------------------|-------|---------------|
| F1  | Wrong status codes in HTTP responses | Analysability | **Invalid Response Data Fault** | Maintainability |
| F2  | Incorrect password-length validation | Confidentiality | **Insufficient Credentials Accepted** | Security |
| F3  | Overwriting instead of combining results | Functional Completeness | Internal Fault | Implementation |
| F4  | Incorrect `null`-checks on collections | Functional Completeness | Internal Fault | Implementation |
| F5  | Incorrect `null`-checks on `Optional` objects | Functional Completeness | Internal Fault | Implementation |
| F6  | Incorrect handling of non-existent routes | Functional Completeness | Internal Fault | Implementation |
| F7  | Index conflict with `ConsignPrice` objects in database | Integrity | Not Validating Input/Data | Security |
| F8  | Missing null-checks leading to an unhandled `NullPointerException` | Functional Completeness | Internal Fault | Implementation |
| F9  | Improper date handling in URL path variables | Functional Completeness | Internal Fault | Implementation |
| F10 | Misuse of `java.util.Date` constructor | Functional Completeness | Internal Fault | Implementation |
| F11 | Inconsistent return types in fallback methods | Analysability | **Invalid Response Data Fault** | Maintainability |
| F12 | Publicly accessible admin paths due to improper security configuration | Authenticity | **Faulty Authorization** | Security |
| F13 | Invalid endpoint call for empty path variables | Analysability | **Invalid Request Data Fault** | Maintainability |
| F14 | Incorrect usage of `BigDecimal.add` | Functional Completeness | Internal Fault | Implementation |
| F15 | Improper ordering of security matchers | Authenticity | **Faulty Authorization** | Security |
| F16 | Insufficient timeout settings | Temporal Behavior | Long Response Time | Service Discovery |
| F17 | Misconfigured initialization data | Integrity | Not Validating Input/Data | Security |
| F18 | Comparing `travelDate` to the wrong field | Functional Completeness | Internal Fault | Implementation |
| F19 | Reversed logic for cookie validation | Functional Completeness | Internal Fault | Implementation |
| F20 | Missing `isEmpty`-check on response data | Integrity | Not Validating Input/Data | Security |
| F21 | Potentially infinite loop in seat assignment | Functional Completeness | Internal Fault | Implementation |
| F22 | Incorrect status code for missing authorization | Analysability | **Invalid Response Data Fault** | Maintainability |
| F23 | Wrong order of `if`-conditions | Functional Completeness | Internal Fault | Implementation |
| F24 | Incorrect HTTP method in HTTP request | Analysability | **Invalid Request Data Fault** | Maintainability |
| F25 | Comparing enumeration constant to the wrong field | Functional Completeness | Internal Fault | Implementation |
| F26 | Security configuration mismatch | Authenticity | **Faulty Authorization** | Security |
| F27 | Missing check for `UUID` in path variable | Integrity | Not Validating Input/Data | Security |