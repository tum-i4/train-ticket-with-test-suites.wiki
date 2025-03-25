## Directly Resolved Faults

* **F5a:** Resolved with commit [change to mysql ts-train](https://github.com/FudanSELab/train-ticket/pull/188/commits/0e622e2701f6ca5f883fbbf2cdacea971ea033fe) - April 29, 2022

  The `ts-train-service` now correctly perform an `isPresent()`-check instead of the previous incorrect `null`-check:

  ![image](https://github.com/user-attachments/assets/d8d617f2-683f-4f54-bb16-227021bda4ec)
* **F5b:** Resolved with commit [fix station](https://github.com/FudanSELab/train-ticket/pull/227/commits/1aec822d92c410e77466b71b7d104927368834fc#diff-4bb901d7d57e8944be72ae077e9623ae837eac73cfad167d44d3644cd9e7b5e5) - Jul 13, 2022

  The `ts-station-service` now correctly perform an `isPresent()`-check instead of the previous incorrect `null`-check:

  ![image](https://github.com/user-attachments/assets/8dca49e5-4a8a-4d85-917f-acd2419403a9)
* **F9a and F9b:** Resolved with commit [fix Order/Orderother about date type bug](https://github.com/FudanSELab/train-ticket/pull/227/commits/f0bc35ec48ce3f393517716592d3230617b70e28) - July 28, 2022

  Instead of receiving a `Date` object as a path variable, the `ts-order-service` and `ts-order-other-service` now correctly accept a string object as a path variable, which is then correctly transformed into the desired `Date` object:

  ![image](https://github.com/user-attachments/assets/640cb1ff-d381-4802-829c-20421999fc61)
* **F13a:** Resolved with commit [optimize travel and seat loop dependency](https://github.com/FudanSELab/train-ticket/pull/227/commits/0fc20cdb1018b02dcf74ec5d489fbadda45f709c) - July 21, 2022

  The `ts-basic-service` now no longer generates an empty string that will be used as a path variable for the `ts-price-service`, and instead correctly returns an unsuccessful response beforehand:

  ![image](https://github.com/user-attachments/assets/22035fa9-48de-4ecc-9dfb-c6eabc3bad34)
* **F16a and F16b:** Resolved with commit [modify timeout value](https://github.com/FudanSELab/train-ticket/commit/a4ed2433b0b6ab6e0d60115fc19efecb2548c6cd) - June 8, 2020

  The timeout values defined in the controller classes of the `ts-preserve-service` and `ts-preserve-other-service` were increased from 5000 milliseconds to 20000 milliseconds to resolve the insufficient timeout value:

  ![image](https://github.com/user-attachments/assets/448c4feb-643b-4481-85cf-b308ff544278)
* **F27b:** Resolved with commit [Hd mysql](https://github.com/FudanSELab/train-ticket/commit/c18acfbe3a00b09c4bb54ba2c3ef0e2b6022da1f#diff-5e4589c7045f4aa43ff460429768d9822520aeddfd511518fed75fc4e8c5a8c8) - June 12, 2022

  All faults related to F27 stemmed from failing to check whether a string could be converted to a UUID before attempting the conversion, leading to a `NumberFormatException`. In the `ts-security-service`, this fault was addressed by changing the data type of identifiers from UUID to string, eliminating the need for conversion:

  ![image](https://github.com/user-attachments/assets/d79f48a1-7719-4dc8-8e7d-dd08f753c004)
* **F27c:** Resolved with commit [change to mysql ts-auth](https://github.com/FudanSELab/train-ticket/pull/188/commits/953a95d46be74ec9698b6dc717b4a635c19d1dcc) - April 29, 2022

  All faults related to F27 stemmed from failing to check whether a string could be converted to a UUID before attempting the conversion, leading to a `NumberFormatException`. In the `ts-auth-service`, this fault was addressed by changing the data type of identifiers from UUID to string, eliminating the need for conversion:

  ![image](https://github.com/user-attachments/assets/0041401c-9391-407d-b5a2-f803dfedfa44)

## Indirectly Resolved Faults

* **F6:** Indirectly resolved with commit [optimize travel and seat loop dependency](https://github.com/FudanSELab/train-ticket/pull/227/commits/0fc20cdb1018b02dcf74ec5d489fbadda45f709c#diff-e25e64401a2eea998f3ccf9d47ed5baec57d6ab2c0b0274137ee878a1984d648) - July 21, 2022

  F6 involved a faulty `null`-check, as the method `getRouteByRouteId()` within the `ts-travel-service` incorrectly returned a new route object with default (uninitialized) values when no matching route was found. While this method remains unaltered in version 1.0.0, the service implementation no longer invokes it, thereby avoiding the fault as a byproduct:

  ![image](https://github.com/user-attachments/assets/b2ec43d1-6fcd-4b50-89f7-d0943da599d5)
* **F11:** Indirectly resolved with commit [remove hystrix](https://github.com/FudanSELab/train-ticket/commit/cab7d8195025c571f86278f9f56f3838943dbaa2) - July 19, 2020

  The mismatch between two different data types (`HTTPEntity` vs. `ResponseEntity<Response>`) is no longer present in version 1.0.0. However, the commit which resolved the fault deleted all occurrences of fallback methods. Therefore, whether this fault was recognized and intentionally addressed by its developers or resolved as a byproduct of broader changes remains unknown:

  ![image](https://github.com/user-attachments/assets/26c1a9e7-b556-4cdd-bfca-807bd4740ac1)
* **F13b and F13c:** Indirectly resolved with commit [delete service ticketinfo](https://github.com/FudanSELab/train-ticket/pull/227/commits/194860f3787df67e04e714ca602107492ec97aa6) - December 31, 2021

  F13b and F13c involved passing an empty string variable as a path to the ts-ticketinfo-service. The `ts-ticketinfo-service` was removed entirely with this commit, removing the request made to this service and indirectly resolving these faults in the `ts-travel-service` (F13b) and `ts-travel2-service` (F13c).
* **F20a and F20b:** Indirectly resolved with commit [fix bugs](https://github.com/FudanSELab/train-ticket/pull/223/commits/7daba5e104d9bc1bc74298bccba08f135513b891#diff-12e149c1e7a77632a1cc9e379d146a29f39260121eeb4116f11ee0af6d791d60) - July 26, 2022

  An unhandled `IndexOutOfBoundsException` occurred in the `ts-order-service` (F20a) and `ts-order-other-service` (F20b) due to unchecked access to an empty list of stations returned by the requested `ts-station-service`. Within both services, this request to the `ts-station-service` has been commented out, which resolved the fault in the process of this change. It remains unclear whether this request was commented out specifically to address this fault or was part of broader service changes:

  ![image](https://github.com/user-attachments/assets/6e1528ac-0d96-4144-9b55-f7e71cd3373a)

## Partially Resolved Faults

* **F4a:** Partially resolved with commit [Station food](https://github.com/FudanSELab/train-ticket/pull/227/commits/1f1f713eb4ca0d5c7d39d0d1b3d40d690453d546#diff-18a06112e8106ddeea75a880fb5518046ecad1759198a8f3bb414c67904445cd) (January 4, 2022) and [Fix food service](https://github.com/FudanSELab/train-ticket/pull/227/commits/25cdce3f434c3a0e284cbf2c0ff0ed2595409837#diff-73bbbcfb9ad2b989b7d6f2b3470410ccb7c68477dd8e410da805faeb6fe26b25) (July 27, 2022)

  F4a involved an incorrect null-check with a repository method that never returns null. The `ts-food-map-service`, which previously contained multiple instance of this fault, was removed. Its functionality was split into two new services: `ts-train-food-service` and `ts-station-food-service` with commit [Station food](https://github.com/FudanSELab/train-ticket/pull/227/commits/1f1f713eb4ca0d5c7d39d0d1b3d40d690453d546#diff-18a06112e8106ddeea75a880fb5518046ecad1759198a8f3bb414c67904445cd) (January 4, 2022).

  In the `ts-train-food-service`, the fault was addressed , as the repository method has been altered with commit<span dir=""> </span>[Fix food service](https://github.com/FudanSELab/train-ticket/pull/227/commits/25cdce3f434c3a0e284cbf2c0ff0ed2595409837#diff-73bbbcfb9ad2b989b7d6f2b3470410ccb7c68477dd8e410da805faeb6fe26b25) (July 27, 2022) to be able to return null, as it returns a single object instead of a list:

  ![image](https://github.com/user-attachments/assets/3ca0fc17-e8e2-41c5-8ed5-4c719a55935a)

  However, in the `ts-station-food-service`, the method containing the fault remains unchanged from its previous implementation in the `ts-food-map-service`:

  ![image](https://github.com/user-attachments/assets/d5f8011f-b5f4-4fc0-ae03-ab740d2c5126)

  Consequently, F4a has only been partially resolved.
* **F27e and F27f:** Partially resolved with commit [Cqq mysql](https://github.com/FudanSELab/train-ticket/pull/227/commits/5d79f31443dfbb4f1c4d9813e6f600ddb6c4231b) - June 10, 2022

  All faults related to F27 stemmed from failing to check whether a string could be converted to a UUID before attempting the conversion, leading to a `NumberFormatException`. In the `ts-order-other-service` (F27e) and `ts-order-service` (F27f), this fault occurred multiple times within the same service. While most of these occurrences have been resolved by changing the data type of identifiers from UUID to string, eliminating the need for conversion:

  ![image](https://github.com/user-attachments/assets/981a6203-5b8b-45ed-9a18-fade1fae3809)

  the `deleteOrder()` method within both services remains unresolved:

  ![image](https://github.com/user-attachments/assets/2aaf2084-1b07-4af5-8b45-14ec13acec8f)

  Consequently, F27e and F27f have only partially been resolved.