# **Which Tests Uncover Which Faults?**

The combination of the test suites revealed that the test cases of the combined test suite fall into one of three categories: **Happy Test Case, Edge Case Test, and Syntactic Test Case**. To determine which faults were discovered by which type of test case, we first extracted the fault-uncovering test cases through a keyword-based search. Each test case was then classified into one of the three types. A fault was labeled as **Happy, Edge Case,** or **Syntactic** if all test cases uncovering this fault were of the same type. If tests of different types uncovered the same fault, we labeled this fault accordingly (e.g., F4a: Happy & Edge Case).

The following list highlights all test cases that uncovered each fault, along with their classification by test case type:

- **F1a: Happy**

  `FAILING_testCreateAlreadyExists()` → Happy

  `FAILING_testUpdateMissingObject()` → Happy
- **F1b: Happy**

  `FAILING_testCreateAlreadyExists()` → Happy

  `FAILING_testUpdateMissingObject()` → Happy
- **F2: Edge Case**

  `FAILING_testCreateDefaultAuthUserPasswordTooShort()` → Edge Case

  `FAILING_testRegisterUserPasswordTooShort()` → Edge Case
- **F3: Happy**

  `FAILING_testGetAllTravelsTravel2NoContent()` → Edge Case
- **F4a: Happy & Edge Case**

  `FAILING_testGetTrainFoodTripNotExists()` → Happy

  `FAILING_testGetFoodStoresByStationIdsZeroObjects()` → Happy

  `FAILING_testGetFoodStoresByStationIdsEmptyList()` → Edge Case
- **F4b: Happy**

  `FAILING_testAddMoneyNoMatchingId()` → Happy

  `FAILING_testDrawbackNoMatchingId()` → Happy
- **F4c: Happy & Edge Case**

  `FAILING_testGetTripByRouteMixedMatchingElementsInDatabase()` → Edge Case

  `FAILING_testGetTripByRouteNoMatchingElementInDatabase()` → Happy
- **F4d: Happy & Edge Case**

  `FAILING_testGetTripByRouteMixedMatchingElementsInDatabase()` → Edge Case

  `FAILING_testGetTripByRouteNoMatchingElementInDatabase()` → Happy
- **F4e: Happy**

  `FAILING_testRebookLoginIdNonExisting()` → Happy
- **F4f: Happy**

  `FAILING_testGetAllOrdersZeroObjects()` → Happy
- **F5a: Happy**

  `FAILING_testCreateValidObject()` → Happy

  `FAILING_testDeleteTrainTypeNonExistingId()` → Happy

  `FAILING_testUpdateTrainTypeMissingObject()` → Happy
- **F5b: Happy & Edge Case**

  `FAILING_testDeleteNewStationNotExists()` → Happy

  `FAILING_testCreateValidObject()` → Happy

  `FAILING_testCreateNullAttributes()` → Edge Case

  `FAILING_testCreateStaytimeSmallest()` → Edge Case

  `FAILING_testUpdateNewStationNotExists()` → Happy
- **F6: Edge Case**

  `FAILING_testGetRouteByTripIdRouteNotExists()` → Edge Case

  `FAILING_testGetRouteByTripIdElementInDatabaseRouteServiceFailure()` → Edge Case
- **F7: Edge Case**

  `FAILING_testGetPriceInfoMultipleConsignPriceInDatabase()` → Edge Case

  `FAILING_testGetPriceConfigMultipleObjectsInDatabase()` → Edge Case

  `FAILING_testCreateAndModifyMultipleConsignPriceInDatabase()` → Edge Case
- **F8a: Edge Case**

  `FAILING_testGetAllAssurancesElementInDatabaseNotFullyDefined()` → Edge Case
- **F8b: Edge Case**

  `FAILING_testGetPriceByWeightAndRegionNoConsignPriceAtIndex0()` → Edge Case

  `FAILING_testGetPriceConfigNoObjectInDatabase()` → Edge Case

  `FAILING_testGetPriceInfoNoObjectInDatabase()` → Edge Case
- **F8c: Edge Case**

  `FAILING_testCreateAndModifyRouteStationListDistanceListNull()` → Edge Case
- **F9a: Happy & Edge Case & Syntactic**

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMatchingId()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderNotMatchingId()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMultipleId()` → Syntactic

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` Edge Case

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMatchingOrder()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersNoMatchingOrder()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMultipleData()` → Edge Case
- **F9b: Happy & Edge Case & Syntactic**

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMatchingId()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderNotMatchingId()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMultipleId()` → Syntactic

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` → Edge Case

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMatchingOrder()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersNoMatchingOrder()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMultipleData()` → Edge Case
- **F10: Happy**

  `FAILING_testCalculateRefundOrderPaidFromPastOrderOtherServiceSuccess()` → Happy

  `FAILING_testCalculateRefundOrderPaidFromPastOrderServiceSuccess()` → Happy
- **F11: Happy & Edge Case & Syntactic**

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdNoExist()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdElementInDatabase()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdMultipleId()`→ Syntactic

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdMissingId()` → Syntactic

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdMalformedURL()` → Syntactic

  `FIXED_PREVIOUSLY_FAILING_testSaveUserUsernameAlreadyExists()` → Happy

  `FIXED_PREVIOUSLY_FAILING_testSaveUserUsernameDoesNotExist()` → Edge Case

  `FIXED_PREVIOUSLY_FAILING_testSaveUserUsernameDoesNotExistIdNull()` → Edge Case

  `FIXED_PREVIOUSLY_FAILING_testSaveUserIdAlreadyExists()` → Edge Case

  `FIXED_PREVIOUSLY_FAILING_testSaveUserNameAlreadyExists()` → Edge Case
- **F12: Edge case**

  `FAILING_testPostCreateAdminOrderAlteredURL()` → Edge Case

  `FAILING_testPutUpdateAdminOrderAlteredURL()` → Edge Case
- **F13a: Happy**

  `FAILING_testQueryForTravelNotExistingTrainType()` → Happy
- **F13b: Edge case**

  `FAILING_testGetTripAllDetailInfoFromToEmptyStrings()` → Edge Case
- **F13c: Edge case**

  `FAILING_testGetTripAllDetailInfoFromToEmptyStrings()` → Edge Case
- **F14: Happy & Edge Case**

  `FAILING_testPayDifferenceDuplicatePayment()` → Happy

  `FAILING_testPayDifferenceNegativePrice()` → Edge Case

  `FAILING_testPayDifferencePaymentFailed()` → Happy
- **F15a: Edge case**

  `FAILING_testDeleteConfigAuthMissingAuthorization()` → Edge Case

  `FAILING_testDeleteConfigAuthUser()` → Edge Case

  `FAILING_testPostCreateConfigAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostCreateConfigAuthUser()` → Edge Case

  `FAILING_testPutUpdateConfigAuthMissingAuthorization()` → Edge Case

  `FAILING_testPutUpdateConfigAuthUser()` → Edge Case
- **F15b: Edge case**

  `FAILING_testDeleteUserByIdAuthMissingAuthorization()` → Edge Case
- **F16a: Happy**

  `FIXED_PREVIOUSLY_FAILING_testPreserveCorrectObject()` → Happy
- **F16b: Happy**

  `FIXED_PREVIOUSLY_FAILING_testPreserveCorrectObject()` → Happy
- **F17a: Edge case**

  `FAILING_testGetSoldTicketsOrderSeatNumberNotANumber()` → Edge Case
- **F17b: Edge case**

  `FAILING_testGetSoldTicketsOrderSeatNumberNotANumber()` → Edge Case
- **F18a: Edge case**

  `FAILING_testQueryOrdersCorrectTravelDatePassFlag()` → Edge Case

  `FAILING_testQueryOrdersForRefreshCorrectTravelDatePassFlag()` → Edge Case
- **F18b: Edge case**

  `FAILING_testQueryOrdersCorrectTravelDatePassFlag()` → Edge Case

  `FAILING_testQueryOrdersForRefreshCorrectTravelDatePassFlag()` → Edge Case
- **F19: Happy**

  `FAILING_testGenerateImageCodeCookieNoValue()` → Happy
- **F20a: Edge case**

  `FAILING_testQueryOrdersForRefreshNoStationNameFound()` → Edge Case
- **F20b: Edge case**

  `FAILING_testQueryOrdersForRefreshNoStationNameFound()` → Edge Case
- **F21: Edge case**

  `UNSTABLE_testDistributeSeatSeatTypeOutOfRange()` → Edge Case

  `FAILING_testDistributeSeatSeatTypeOutOfRange()` → Edge Case
- **F22: Edge case**

  `FAILING_testDeleteSecurityConfigAuthMissingAuthorization()` → Edge Case

  `FAILING_testGetCheckAccountIdAuthMissingAuthorization()` → Edge Case

  `FAILING_testGetFindAllSecurityConfigAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostAddNewSecurityConfigAuthMissingAuthorization()` → Edge Case

  `FAILING_testPutModifySecurityConfigAuthMissingAuthorization()` → Edge Case

  `FAILING_testDeleteOrderAuthMissingAuthorization()` → Edge Case

  `FAILING_testGetAllOrdersAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostAddOrderAuthMissingAuthorization()` → Edge Case

  `FAILING_testPutUpdateOrderAuthMissingAuthorization()` → Edge Case

  `FAILING_testDeleteRouteAuthMissingAuthorization()` → Edge Case

  `FAILING_testGetAllRoutesAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostAddRouteAuthMissingAuthorization()` → Edge Case

  `FAILING_testGetTicketCollectAuthMissingAuthorization()` → Edge Case

  `FAILING_testGetTicketExecuteAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostOrderCancelAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostOrderChangedAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostOrderCreateAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostPreserveAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostCreateAdminOrderAuthMissingAuthorization()` → Edge Case

  `FAILING_testPostCreateOrderAuthMissingAuthorization()` → Edge Case

  `FAILING_testPutUpdateAdminOrderAuthMissingAuthorization()` → Edge Case

  `FAILING_testPutUpdateOrderAuthMissingAuthorization()` → Edge Case

  `FAILING_testPreserveAssuranceInvalid()` → Edge Case

  `FAILING_testPreserveAssuranceInvalid()` → Edge Case
- **F23: Happy**

  `FAILING_testRebookOrderStatusChange()` → Happy

  `FAILING_testRebookOrderStatusCollected()` → Happy
- **F24: Happy**

  `FAILING_testRebookCorrectObject()` → Happy

  `FAILING_testPayDifferenceCorrectObject()` → Happy
- **F25a: Edge case**

  `FAILING_testRebookTooFewSeats()` → Edge Case

  `FAILING_testRebookTooFewSeats()` → Edge Case
- **F25b: Edge case**

  `FAILING_testPreserveSeattypeTooFewSeats()` → Edge Case

  `FAILING_testPreserveSeatTooFewSeats()` → Edge Case
- **F25c: Edge case**

  `FAILING_testPreserveSeattypeTooFewSeats()` → Edge Case

  `FAILING_testPreserveSeatTooFewSeats()` → Edge Case
- **F26: Edge case**

  `FAILING_testDeleteOrderAuthMissingAuthorization()` → Edge Case
- **F27a: Edge case**

  `FAILING_testDeleteAssuranceByOrderIdInvalidUUIDFormat()` → Edge Case

  `FAILING_testDeleteAssuranceByIdInvalidUUIDFormat()` → Edge Case

  `FAILING_testCreateNewAssuranceInvalidUUIDFormat()` → Edge Case

  `FAILING_testFindAssuranceByIdInvalidUUIDFormat()` → Edge Case

  `FAILING_testFindAssuranceByOrderIdInvalidUUIDFormat()` → Edge Case

  `FAILING_testModifyAssuranceInvalidIdFormat()` → Edge Case
- **F27b: Edge case**

  `FAILING_testDeleteSecurityConfigInvalidUUIDFormat()` → Edge Case
- **F27c: Edge case**

  `FAILING_testDeleteUserByIdInvalidIdFormat()` → Edge Case

  `FAILING_testCreateDefaultAuthUserIncorrectUUIDFormat()` → Edge Case
- **F27d: Edge case**

  `FAILING_testDeleteFoodOrderIncorrectFormatId()` → Edge Case
- **F27e: Edge case**

  `FAILING_testDeleteOrderIncorrectUUIDFormat()` → Edge Case

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` → Edge Case

  `FAILING_testGetOrderByIdIncorrectFormatId()` → Edge Case

  `FAILING_testGetOrderPriceIncorrectFormatId()` → Edge Case

  `FAILING_testModifyOrderIncorrectFormatId()` → Edge Case

  `FAILING_testPayOrderIncorrectFormatId()` → Edge Case
- **F27f: Edge case**

  `FAILING_testGetOrderPriceIncorrectFormatId()` → Edge Case

  `FAILING_testDeleteOrderIncorrectFormatId()` → Edge Case

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` → Edge Case

  `FAILING_testGetOrderByIdIncorrectFormatId()` → Edge Case

  `FAILING_testModifyOrderIncorrectFormatId()` → Edge Case

  `FAILING_testPayOrderIncorrectFormatId()` → Edge Case