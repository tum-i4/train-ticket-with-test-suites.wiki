## Waseem et al.

Taxonomy of issues in microservice systems.

| Fault ID | Fault Description | Category | Sub-Category | Type of Issue |
|----------|------------------|----------|--------------|--------------|
| F1  | Wrong status codes in HTTP responses | Technical Debt | Code Debt | Inconsistent Code |
| F2 | Incorrect password-length validation | Technical Debt | Code Debt | **Logic Sequence Error** |
| F3 | Overwriting instead of combining results | Technical Debt | Code Debt | **Data Overwrite Error** |
| F4 | Incorrect `null`-checks on collections | Technical Debt | Code Debt | **Condition Logic Error** |
| F5 | Incorrect `null`-checks on `Optional` objects | Technical Debt | Code Debt | **Condition Logic Error** |
| F6 | Incorrect handling of non-existent routes | Technical Debt | Code Debt | **Condition Logic Error** |
| F7  | Index conflict with `ConsignPrice` objects in database | Technical Debt | Code Debt | **Insufficient Value Validation** |
| F8  | Missing null-checks leading to an unhandled `NullPointerException` | Technical Debt | Code Debt | **Insufficient Value Validation** |
| F9  | Improper date handling in URL path variables | Technical Debt | Code Debt | **Insufficient Value Validation** |
| F10 | Misuse of `java.util.Date` constructor | Technical Debt | Code Debt | **Initialization Error** |
| F11 | Inconsistent return types in fallback methods | Compilation Issue | Syntax Error | - |
| F12 | Publicly accessible admin paths due to improper security configuration | Security Issue | Authorization | Handling Authorization Header |
| F13 | Invalid endpoint call for empty path variables | Technical Debt | Code Debt | **Insufficient Value Validation** |
| F14 | Incorrect usage of `BigDecimal.add` | Technical Debt | Code Debt | **Ignored Return Value** |
| F15 | Improper ordering of security matchers | Security Issue | Authorization | Handling Authorization Header |
| F16 | Insufficient timeout settings | Exception Handling | Communication Exception | Timeout Error |
| F17 | Misconfigured initialization data | Technical Debt | Code Debt | **Insufficient Value Validation** |
| F18 | Comparing `travelDate` to the wrong field | Technical Debt | Code Debt | **Condition Logic Error** |
| F19 | Reversed logic for cookie validation | Technical Debt | Code Debt | **Condition Logic Error** |
| F20 | Missing `isEmpty`-check on response data | Technical Debt | Code Debt | **Insufficient Value Validation** |
| F21 | Potentially infinite loop in seat assignment | Technical Debt | Code Debt | **Infinite Loop** |
| F22 | Incorrect status code for missing authorization | Technical Debt | Code Debt | Inconsistent Code |
| F23 | Wrong order of `if`-conditions | Technical Debt | Code Debt | **Logic Sequence Error** |
| F24 | Incorrect HTTP method in HTTP request | Service Execution | Service Communication | HTTP Connection |
| F25 | Comparing enumeration constant to the wrong field | Technical Debt | Code Debt | **Condition Logic Error** |
| F26 | Security configuration mismatch | Security Issue | Authorization | Handling Authorization Header |
| F27 | Missing check for `UUID` in path variable | Technical Debt | Code Debt | **Insufficient Value Validation** |