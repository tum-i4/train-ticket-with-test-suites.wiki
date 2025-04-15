Taxonomy of integration-relevant faults.

> The taxonomy of Gregor et al. can be found in L. Gregor, A. Hentschel, L. Kastner, and A. Pretschner, “A
Taxonomy of Integration-Relevant Faults for Microservice Testing.”
in Proceedings of the 18th IEEE International Conference on
Software Testing, Verification and Validation, 2025. [Online]. Available:
https://mediatum.ub.tum.de/doc/1766486/

| Fault ID | Category           | Sub-Category                  | Sub-Sub-Category     |
|----------|--------------------|------------------------------|----------------------|
| F12  | Connection Fault   | $${\color{magenta}Unauthorized \space Access \space Granted}$$ |                      |
| F13 | Execution Fault    | Incorrect Result             | Incorrect Input      |
| F15  | Connection Fault   | $${\color{magenta}Unauthorized \space Access \space Granted}$$ |                      |
| F16  | Execution Fault    | Timed Out                    | Service Too Slow    |
| F24 | Connection Fault   | Connection Denied            | Wrong Configuration  |
| F26  | Connection Fault   | $${\color{magenta}Unauthorized \space Access \space Granted}$$ |  

## Explanation

### F12: Connection Fault → $${\color{magenta}Unauthorized \space Access \space Granted}$$

F12 allows users to bypass administrator-only restrictions by appending a trailing slash to the path. As this fault results in incorrect behavior (unintended access), the fault could be assigned to the top-level category Execution Fault. Nonetheless, since this fault is related to requesting service endpoints, F12 fits more accurately to Connection Fault. However, the taxonomy provides no subcategory covering scenarios where unauthorized access is incorrectly granted. Therefore, as F12 does not align with any existing subcategory, we introduced a custom subcategory, Unauthorized Access Granted, that highlights a fault not captured by the taxonomy.

### F13: Execution Fault → Incorrect Result → Incorrect Input

F13 causes an invalid request to be sent when an empty string is provided as the path variable. While it might appear as a Connection Fault, this fault does not lie in the connection between services (since the correct service is addressed) but rather in the misconfiguration of a parameter. The incorrect input of an empty string in the URL path leads to the unexpected outcome of an exception. Consequently, F13 fits most accurately under Execution Fault → Incorrect Result → Incorrect Input.

### F15: Connection Fault → ${\color{magenta}Unauthorized \space Access \space Granted}$

F15 involves an incorrect order of the andMatchers in the Spring Security configuration that allows users to access protected endpoints without proper authorization. Similar to F12, this fault could be assigned to Execution Fault, as it leads to the unexpected outcome of granting users unrestricted access. Nonetheless, like F12, this fault aligns better with Connection Fault, as F15 manifests when services request such misconfigured endpoints. Since this taxonomy does not provide a subcategory for incorrectly allowing unrestricted access, we also assigned this fault to the custom subcategory Unauthorized Access Granted.

### F16: Execution Fault → Timed Out → Service Too Slow

F16 results in a timeout exception, as the specified timeout values in ts-preserve-service and ts-preserve-other-service are insufficient. There are three subcategories in this taxonomy related to timeouts: one under the category of Connection Fault, another under Service Deployment Fault, and a third under Execution Fault. This fault cannot reasonably be classified to Service Deployment Fault since it is unrelated to the service deployment. Furthermore, it cannot be classified as a Connection Fault, as the connection does not time out due to overloaded or unresponsive services. Instead, the services called by ts-preserve-service or ts-preserve-other service are too slow in their execution, requiring more time than the specified timeout value permits. Therefore, this fault aligns most closely with the category Execution Fault → Timed Out → Service Too Slow.

### F24: Connection Fault → Connection Denied → Wrong Configuration

F24 unexpectedly triggers a 405 (Method Not Allowed) because the ts-rebook-service misconfigures the HTTP method for an endpoint in the ts-order-service to POST instead of DELETE. As this fault is related to the connection between the ts-rebook- service and ts-order service, and the request is denied by the ts-order-service due to a misconfiguration of the endpoint, F24 is most accurately placed in Connection Fault → Connection Denied → Wrong Configuration.

### F26: Connection Fault → ${\color{magenta}Unauthorized \space Access \space Granted}$

F26 involves a mismatch in the security configuration, where the path of an endpoint is incompletely specified, allowing unauthorized access to an endpoint that should have been restricted. Like F12 and F15, this fault fits most accurately to the top-level category of Connection Fault. However, due to a missing subcategory covering a scenario where restricted access is incorrectly granted, F26 was assigned to the custom subcategory Unauthorized Access Granted.