We initially identified a total of 51 faults in the TrainTicket system. However, we
found that the same fault often occurred across multiple services. Using our naming
convention, we assigned the same number to identical fault types
across services and differentiated their occurrences with letter suffixes (e.g., F5a and
F5b). Without considering these letter suffixes, we arrive at 27 distinct faults.

This section describes these 27 distinct faults, including a mention of the services
affected by each. Where necessary, we have included simplified code snippets from the
source code to better illustrate the faults.

## F1: Wrong status codes in HTTP responses
The system uses integer values to represent HTTP response statuses (1 for success, 0
for failure). However, the endpoints of the `ts-travel2-service` (F1a) and `ts-travel-`
`service` (F1b) consistently return a status of 1, regardless of whether the response is
successful.

## F2: Incorrect password-length validation
The `ts-auth-service` can create new accounts with empty or overly short passwords
as the service checks the length of the password after encoding it with passwordEncoder.
Since the encoded password consistently exceeds the six-character minimum, an error
indicating that the password is too short is never thrown.

## F3: Overwriting intead of combining results
The `ts-admin-travel-service` combines the results of the `ts-travel-service` and
`ts-travel2-service` to a list. However, instead of correctly appending the results of
each service to the list, the results of the first service are overwritten with the results
of the second service. Consequently, if the second service returns no content, the
overall response incorrectly becomes "No Content," even if the result of the first service
contained valid data.

## F4: Incorrect null-checks on collections
Performing a null-check on repository methods that return a collection. When these
methods do not find any entities, an empty collection is returned instead of null [44].
As a result, null-check conditions will constantly evaluate to false. The same fault
appears in the `ts-food-map-service` (F4a), `ts-inside-payment-service` (F4b), `ts-`
`travel2-service` (F4c), `ts-travel-service` (F4d), `ts-rebook-service` (F4e), and `ts-`
`order-other-service` (F4f).

## F5: Incorrect null-checks on Optionals objects
Performing a null-check on repository methods that return `Optional`. When these
methods find no results, `Optional.empty()` is returned instead of null [45], meaning
null-check conditions consistently evaluate to false. This fault recurs in the `ts-train-`
`service` (F5a) and `ts-station-service` (F5b).

## F6: Incorrect handling for non-existent routes
When the `ts-travel-service` calls the ts-route-service to retrieve a route, the sce-
nario in which the requested route does not exist is not handled correctly. In the method
for invoking the `ts-route-service`, the `ts-travel-service` configures a new route
object with default (uninitialized) values when no matching route is found. However, as
the results of this endpoint are subsequently null-checked, the service will incorrectly
treat the default route as valid, causing unexpected behavior (e.g., a successful response
for a route that does not exist).

![image](https://github.com/user-attachments/assets/de124584-cf55-4258-8b29-5782448242e5)

## F7: Index conflict with ConsignPrice objects in database
`ConsignPrice` objects have an index as an attribute. When creating a new `ConsignPrice`
object, the `ts-consign-price-service` consistently assigns an index value of 0 before
saving the object to the database. However, when multiple `ConsignPrice` objects share
index 0 in the database, calling `repository.findByIndex(0)` will cause an error since
the method can only return a single result, yet there are multiple matching entries.

## F8: Missing null-checks leading to an unhandled NullPointerException
Certain services, including `ts-assurance-service` (F8a), `ts-consign-price-service`
(F8b), and `ts-route-service` (F8c), do not implement fallback mechanisms or explicit
null-checks before accessing and utilizing objects that might be null, which can trigger
a `NullPointerException` that goes unhandled.

## F9: Improper date handling in URL path variables
Endpoints of `ts-order-service` (F9a) and `ts-order-other-service` (F9b) accept a
`Date` object as parameter in the URL path. However, the system treats all path parame-
ters as strings and cannot convert arguments into `Date` objects without an annotation
such as `@DateTimeFormat` to declare the field as convertable. Consequently, an
`IllegalArgumentException` arises whenever date values are passed in requests.

## F10: Misuse of java.util.Date constructor
The `ts-cancel-service` constructs a `java.util.Date` object by passing a year, month,
day, hour, minute, and second as arguments. However, the year of the initialized
Date object is calculated by subtracting 1900 from the passed year, which was
not considered when implementing this service. As a result, all generated dates are
1900 years behind the intended value, resulting in unexpected behavior, such as date
comparisons with "today" consistently failing.

## F11: Inconsistent return types in fallback methods
The fallback method in the controller class of the `ts-user-service` returns `HTTPEntity`,
while other methods in the same context return `ResponseEntity<Response>`. This
mismatch causes a compile-time error when the service is executed.

## F12: Publicly accessible admin paths due to improper security configuration
The restriction of access to specific endpoints was not configured to account for the
presence of trailing slashes at the end of the path. As a result, an endpoint restricted
to administrators - e.g., `POST /api/v1/orderservice/order/admin` - becomes publicly
accessible without requiring authorization by appending a trailing slash to the URL
(`POST /api/v1/orderservice/order/admin/`)

## F13: Invalid endpoint call for empty path variables
An incorrect request is made when an empty string is passed as a path variable. This
causes the URL to not match any actual route, resulting in a 404 (Not Found) response
for the `ts-basic-service` (F13a). For the `ts-travel-service` (F13b) and `ts-travel2-`
`service` (F13c), the URL matches a route but with an incorrect HTTP method, leading
to a 405 (Method Not Allowed) response.

## F14: Incorrect usage of BigDecimal.add
In `ts-inside-payment-service`, the method `BigDecimal.add(BigDecimal augend)` is
invoked, which returns the sum of this and augend. However, its return value is
neither stored nor assigned within the service:
As a result, `BigDecimal` objects remain unchanged after calling the add method, leading
to unintended behavior of the service.

![image](https://github.com/user-attachments/assets/74677bcc-dbf2-49b0-8779-fe5a38bcec2f)

## F15: Improper ordering of security matchers
The `SecurityConfig` classes of microservices configure the required authorization
for specific endpoints. The following simplified example demonstrates how such
authorization can be configured:

![image](https://github.com/user-attachments/assets/a48fb08b-f1ff-403e-93fa-0b20a8fc23a8)

In this example, the access to `POST /api/v1/stationservice/stations` is configured
to only be accessible to administrators. `permitAll()` grants unrestricted access to all
other service endpoints. The order of `antMatchers` is crucial, as more general matchers,
such as `/api/v1/stationservice/**`, can override specific matchers if placed before
them. In the case of the `ts-config-service` (F15a) and the ts-user-service
(F15b), the general matcher is incorrectly placed before the specific matchers, resulting
in unrestricted access to all endpoints, including those meant to be restricted.

## F16: Insufficient timeout settings
The timeout values in `ts-preserve-service` (F16a) and `ts-preserve-other-service`
(F16b) are set to 5000 milliseconds, which is insufficient for a successful execution of
their endpoints. Sending requests to either service will, therefore, cause a timeout
exception to be thrown. This timeout may occur due to limitations of locally available
hardware resources, but in such cases, the service should respond with an appropriate
message instead of throwing an unhandled exception.

## F17: Misconfigured initialization data
The `InitData` classes are designed to initialize the services with pre-existing data in
their respective databases. However, there is a misconfiguration of `Order` objects in
the `InitData` of the `ts-order-service` (F17a) and `ts-order-other-service` (F17b).
Precisely, the `seatNumber` field of the `Order` objects is represented as a string containing
both numbers and letters. As these services attempt to parse this string to an integer
without first verifying its convertibility, a `NumberFormatException` is raised.

## F18: Comparing travelDate to the wrong field
Incorrect comparison is performed in the `ts-order-service` (F18a) and `ts-order-`
`other-service` (F18b). Specifically, the `travelDate` field of the Order object is com-
pared with `boughtDateStart`, rather than `travelDateStart`, which is logically incorrect
and leads to an unexpected behavior of the services.

## F19: Reversed logic for cookie validation
The `ts-verification-code-service` processes cookies as follows:
If the cookie value is non-null, a new cookie is generated, overwriting the existing value.
Conversely, if the cookie value is null, the code sets cookieId to `cookie.getValue()`,
which remains null. This logic is inverted to the intended behavior (cookies with
values should be reused, while cookies with missing values require a generation of a
new one), as the current behavior leads to an unhandled exception when the cookieId,
which is null, is used.

![image](https://github.com/user-attachments/assets/afb77350-a58c-49ff-88df-997090c10187)

## F20: Missing isEmpty-check on response data
In both the `ts-order-service` (F20a) and the `ts-order-other-service` (F20b), the
returned list of `Station` objects from the called `ts-station-service` is accessed without
verifying whether the list is empty. Consequently, an `IndexOutOfBoundsException`
arises when the list contains no stations.

## F21: Potentially infinite loop in seat assignment
The `ts-seat-service` contains a while-loop that repeatedly checks if a generated
integer value called seat is already present in `Set<Ticket> soldTickets`. Specifically,
the loop executes the following condition:

![image](https://github.com/user-attachments/assets/44433ed7-ab5e-445d-a678-8483d090d9e5)

If the generated seat number is contained within the set `soldTickets`, a new value is
randomly assigned to seat within a specified range. However, if all possible values for
seat within range are already occupied (i.e., all values within `rand.nextInt(range)`
`+ 1` are present in `soldTickets`), the while loop runs indefinitely. The execution
will, therefore, exceed the timeout value specified in the service and cause a timeout
exception.
Even if not all possible seat values are occupied, the random nature of seat as-
signments may cause the loop to fail to identify an available seat within the specified
timeout period. This behavior makes the `ts-seat-service` unreliable, as the service’s
outcome depends on the number of remaining available seats and the random genera-
tion process.

## F22: Incorrect status code for missing authorization
When making a request without authorization headers to a protected endpoint, the
status code 401 (Unauthorized) should be returned. Instead, the service incorrectly
returns 403 (Forbidden), typically reserved for requests with valid credentials but
insufficient permissions [50].

## F23: Wrong order of if-conditions
In the ts-rebook-service, a more general if condition is implemented before more
specific conditions, causing the latter conditions to become unreachable.

![image](https://github.com/user-attachments/assets/f26e7e61-27e3-4961-a6ed-73eb1279198a)

Following this example, if the status is equal to two, the specific response should be
expected. However, as the first condition evaluates to true beforehand, the function
exits immediately, leading to the subsequent code never being executed.

## F24: Incorrect HTTP method in HTTP request
The `deleteOrder()` method inside the `ts-rebook-service` is intended to send a `DELETE`
request to the endpoint `/api/v1/orderservice/order/{orderID}`. However, this end-
point was incorrectly configured to use the HTTP method `POST` instead of `DELETE`,
resulting in a status 405 (Method Not Allowed).

## F25: Comparing enumeration constant to the wrong field
In `ts-rebook-service` (F25a), `ts-preserve-service` (F25b), and `ts-preserve-other-`
`service` (F25c), `SeatClass` constants are compared against the number of available
seats instead of the ticket’s seat type. This logical error leads to unexpected behavior
in the system.

## F26: Security configuration mismatch
The `SecurityConfig` class of the `ts-order-service` specifies that `DELETE /api/v1/`
`orderservice/order` is restricted to the role of admin or user. However, the specified
path is incomplete and does not match with the actual path requiring authorization
(`DELETE /api/v1/orderservice/order/orderId`). Due to this mismatch, the actual
`DELETE` endpoint of this service can be incorrectly accessed without authorization.

## F27: Missing check for UUID in path variable
Certain endpoints take a UUID as a string from the URL path but do not confirm whether
the provided argument is a valid UUID before conversion:

![image](https://github.com/user-attachments/assets/3acfdcd2-7e72-4f44-83c6-18f5257a5789)

In this example, if a request is sent to this endpoint with a string as a path variable that
cannot be transformed to a UUID, the `UUID.fromString` method will throw an unhandled
`IllegalArgumentException`. This fault occurs in the `ts-assurance-service` (F27a),
`ts-security-service` (F27b), `ts-auth-service` (F27c), `ts-food-service` (F27d), `ts-order-other-service` (F27e), and `ts-order-service` (F27f).

# Faults with Multiple Occurrences within a Single Service

If the same fault occurred across multiple **different** services, we counted these faults separately by appending a letter after the fault number (e.g., F5a occurs in the `ts-train-service`, while the same fault occurring in the `ts-station-service` is labeled with F5b)

However, we did not label faults occurring multiple times **within the same service**. Instead, we noted each fault that occurred multiple times in the same service and counted its occurrences. The following faults occurred multiple times **within the same service**:

* F1a → 2 times
* F4a → 2 times
* F4b → 3 times
* F5a → 3 times
* F5b → 3 times
* F8b → 3 times
* F9a → 2 times
* F9b → 3 times
* F22 → **?\*** times
* F27a → 2 times
* F27d → 2 times
* F27e → 7 times
* F27f → 7 times

All unmentioned faults only occurred once within the same service.

(\*): F22 is a system-wide fault without a single specific service to blame. As a result, it is challenging to determine the exact number of occurrences, not just within the same service but also across multiple services. The fault likely originates from the `SecurityConfig` classes in each service, which suggests that it likely occurs only once within each service.




