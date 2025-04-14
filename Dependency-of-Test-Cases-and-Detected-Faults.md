# Dependency of Faults and Test Levels

A fault was labeled as Component or Integration if all test cases uncovering this fault were of the same test level. If tests of different test levels uncovered the same fault, we labeled this fault accordingly (e.g., F2: Component & Integration).


![Bildschirmfoto 2025-04-14 um 20 36 48](https://github.com/user-attachments/assets/8186366b-b3c2-4b52-b6aa-88dffa732e7b)


The following list highlights all test cases that uncovered each fault, along with their classification by test case level:

- **F1a: Component**

  `FAILING_testCreateAlreadyExists()` → Component

  `FAILING_testUpdateMissingObject()` → Component
  
- **F1b: Component**

  `FAILING_testCreateAlreadyExists()` → Component

  `FAILING_testUpdateMissingObject()` → Component
  
- **F2: Component & Integration**

  `FAILING_testCreateDefaultAuthUserPasswordTooShort()` → Component

  `FAILING_testRegisterUserPasswordTooShort()` → Integration
  
- **F3: Component**

  `FAILING_testGetAllTravelsTravel2NoContent()` → Component
  
- **F4a: Component**

  `FAILING_testGetTrainFoodTripNotExists()` → Component

  `FAILING_testGetFoodStoresByStationIdsZeroObjects()` → Component

  `FAILING_testGetFoodStoresByStationIdsEmptyList()` → Component
  
- **F4b: Component**

  `FAILING_testAddMoneyNoMatchingId()` → Component

  `FAILING_testDrawbackNoMatchingId()` → Component
  
- **F4c: Component**

  `FAILING_testGetTripByRouteMixedMatchingElementsInDatabase()` → Component

  `FAILING_testGetTripByRouteNoMatchingElementInDatabase()` → Component
  
- **F4d: Component**

  `FAILING_testGetTripByRouteMixedMatchingElementsInDatabase()` → Component

  `FAILING_testGetTripByRouteNoMatchingElementInDatabase()` → Component
  
- **F4e: Integration**

  `FAILING_testRebookLoginIdNonExisting()` → Integration
  
- **F4f: Component**

  `FAILING_testGetAllOrdersZeroObjects()` → Component
  
- **F5a: Component**

  `FAILING_testCreateValidObject()` → Component

  `FAILING_testDeleteTrainTypeNonExistingId()` → Component

  `FAILING_testUpdateTrainTypeMissingObject()` → Component
  
- **F5b: Component**

  `FAILING_testDeleteNewStationNotExists()` → Component

  `FAILING_testCreateValidObject()` → Component

  `FAILING_testCreateNullAttributes()` → Component

  `FAILING_testCreateStaytimeSmallest()` → Component

  `FAILING_testUpdateNewStationNotExists()` → Component
  
- **F6: Component & Integration**

  `FAILING_testGetRouteByTripIdRouteNotExists()` → Integration

  `FAILING_testGetRouteByTripIdElementInDatabaseRouteServiceFailure()` → Component
  
- **F7: Component**

  `FAILING_testGetPriceInfoMultipleConsignPriceInDatabase()` → Component

  `FAILING_testGetPriceConfigMultipleObjectsInDatabase()` → Component

  `FAILING_testCreateAndModifyMultipleConsignPriceInDatabase()` → Component
  
- **F8a: Component**

  `FAILING_testGetAllAssurancesElementInDatabaseNotFullyDefined()` → Component
  
- **F8b: Component**

  `FAILING_testGetPriceByWeightAndRegionNoConsignPriceAtIndex0()` → Component

  `FAILING_testGetPriceConfigNoObjectInDatabase()` → Component

  `FAILING_testGetPriceInfoNoObjectInDatabase()` → Component
  
- **F8c: Component**

  `FAILING_testCreateAndModifyRouteStationListDistanceListNull()` → Component
  
- **F9a: Component**

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMatchingId()` → Component

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderNotMatchingId()` → Component

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMultipleId()` → Component

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` Component

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMatchingOrder()` → Component

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersNoMatchingOrder()` → Component

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMultipleData()` → Component
  
- **F9b: Component**

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMatchingId()` → Component

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderNotMatchingId()` → Component

  `FIXED_PREVIOUSLY_FAILING_testCheckSecurityAboutOrderMultipleId()` → Component

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` → Component

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMatchingOrder()` → Component

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersNoMatchingOrder()` → Component

  `FIXED_PREVIOUSLY_FAILING_testQueryAlreadySoldOrdersMultipleData()` → Component
  
- **F10: Component**

  `FAILING_testCalculateRefundOrderPaidFromPastOrderOtherServiceSuccess()` → Component

  `FAILING_testCalculateRefundOrderPaidFromPastOrderServiceSuccess()` → Component
  
- **F11: Component**

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdNoExist()` → Component

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdElementInDatabase()` → Component

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdMultipleId()`→ Component

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdMissingId()` → Component

  `FIXED_PREVIOUSLY_FAILING_testDeleteUserByIdMalformedURL()` → Component

  `FIXED_PREVIOUSLY_FAILING_testSaveUserUsernameAlreadyExists()` → Component

  `FIXED_PREVIOUSLY_FAILING_testSaveUserUsernameDoesNotExist()` → Component

  `FIXED_PREVIOUSLY_FAILING_testSaveUserUsernameDoesNotExistIdNull()` → Component

  `FIXED_PREVIOUSLY_FAILING_testSaveUserIdAlreadyExists()` → Component

  `FIXED_PREVIOUSLY_FAILING_testSaveUserNameAlreadyExists()` → Component
  
- **F12: Component**

  `FAILING_testPostCreateAdminOrderAlteredURL()` → Component

  `FAILING_testPutUpdateAdminOrderAlteredURL()` → Component
  
- **F13a: Integration**

  `FAILING_testQueryForTravelNotExistingTrainType()` → Integration
  
- **F13b: Integration**

  `FAILING_testGetTripAllDetailInfoFromToEmptyStrings()` → Integration
  
- **F13c: Integration**

  `FAILING_testGetTripAllDetailInfoFromToEmptyStrings()` → Integration
  
- **F14: Integration**

  `FAILING_testPayDifferenceDuplicatePayment()` → Integration

  `FAILING_testPayDifferenceNegativePrice()` → Integration

  `FAILING_testPayDifferencePaymentFailed()` → Integration
  
- **F15a: Component**

  `FAILING_testDeleteConfigAuthMissingAuthorization()` → Component

  `FAILING_testDeleteConfigAuthUser()` → Component

  `FAILING_testPostCreateConfigAuthMissingAuthorization()` → Component

  `FAILING_testPostCreateConfigAuthUser()` → Component

  `FAILING_testPutUpdateConfigAuthMissingAuthorization()` → Component

  `FAILING_testPutUpdateConfigAuthUser()` → Component
  
- **F15b: Component**

  `FAILING_testDeleteUserByIdAuthMissingAuthorization()` → Component
  
- **F16a: Integration**

  `FIXED_PREVIOUSLY_FAILING_testPreserveCorrectObject()` → Integration
  
- **F16b: Integration**

  `FIXED_PREVIOUSLY_FAILING_testPreserveCorrectObject()` → Integration
  
- **F17a: Component**

  `FAILING_testGetSoldTicketsOrderSeatNumberNotANumber()` → Component
  
- **F17b: Component**

  `FAILING_testGetSoldTicketsOrderSeatNumberNotANumber()` → Component
  
- **F18a: Component**

  `FAILING_testQueryOrdersCorrectTravelDatePassFlag()` → Component

  `FAILING_testQueryOrdersForRefreshCorrectTravelDatePassFlag()` → Component
  
- **F18b: Component**

  `FAILING_testQueryOrdersCorrectTravelDatePassFlag()` → Component

  `FAILING_testQueryOrdersForRefreshCorrectTravelDatePassFlag()` → Component
  
- **F19: Component**

  `FAILING_testGenerateImageCodeCookieNoValue()` → Component
  
- **F20a: Integration**

  `FAILING_testQueryOrdersForRefreshNoStationNameFound()` → Integration
  
- **F20b: Integration**

  `FAILING_testQueryOrdersForRefreshNoStationNameFound()` → Integration
  
- **F21: Component**

  `UNSTABLE_testDistributeSeatSeatTypeOutOfRange()` → Component

  `FAILING_testDistributeSeatSeatTypeOutOfRange()` → Component
  
- **F22: Component**

  `FAILING_testDeleteSecurityConfigAuthMissingAuthorization()` → Component

  `FAILING_testGetCheckAccountIdAuthMissingAuthorization()` → Component

  `FAILING_testGetFindAllSecurityConfigAuthMissingAuthorization()` → Component

  `FAILING_testPostAddNewSecurityConfigAuthMissingAuthorization()` → Component

  `FAILING_testPutModifySecurityConfigAuthMissingAuthorization()` → Component

  `FAILING_testDeleteOrderAuthMissingAuthorization()` → Component

  `FAILING_testGetAllOrdersAuthMissingAuthorization()` → Component

  `FAILING_testPostAddOrderAuthMissingAuthorization()` → Component

  `FAILING_testPutUpdateOrderAuthMissingAuthorization()` → Component

  `FAILING_testDeleteRouteAuthMissingAuthorization()` → Component

  `FAILING_testGetAllRoutesAuthMissingAuthorization()` → Component

  `FAILING_testPostAddRouteAuthMissingAuthorization()` → Component

  `FAILING_testGetTicketCollectAuthMissingAuthorization()` → Component

  `FAILING_testGetTicketExecuteAuthMissingAuthorization()` → Component

  `FAILING_testPostOrderCancelAuthMissingAuthorization()` → Component

  `FAILING_testPostOrderChangedAuthMissingAuthorization()` → Component

  `FAILING_testPostOrderCreateAuthMissingAuthorization()` → Component

  `FAILING_testPostPreserveAuthMissingAuthorization()` → Component

  `FAILING_testPostCreateAdminOrderAuthMissingAuthorization()` → Component

  `FAILING_testPostCreateOrderAuthMissingAuthorization()` → Component

  `FAILING_testPutUpdateAdminOrderAuthMissingAuthorization()` → Component

  `FAILING_testPutUpdateOrderAuthMissingAuthorization()` → Component

  `FAILING_testPreserveAssuranceInvalid()` → Component

  `FAILING_testPreserveAssuranceInvalid()` → Component
  
- **F23: Component**

  `FAILING_testRebookOrderStatusChange()` → Component

  `FAILING_testRebookOrderStatusCollected()` → Component
  
- **F24: Integration**

  `FAILING_testRebookCorrectObject()` → Integration

  `FAILING_testPayDifferenceCorrectObject()` → Integration
  
- **F25a: Component & Integration**

  `FAILING_testRebookTooFewSeats()` → Component

  `FAILING_testRebookTooFewSeats()` → Integration
  
- **F25b: Component & Integration**

  `FAILING_testPreserveSeattypeTooFewSeats()` → Component

  `FAILING_testPreserveSeatTooFewSeats()` → Integration
  
- **F25c: Component & Integration**

  `FAILING_testPreserveSeattypeTooFewSeats()` → Component

  `FAILING_testPreserveSeatTooFewSeats()` → Integration
  
- **F26: Component**

  `FAILING_testDeleteOrderAuthMissingAuthorization()` → Component
  
- **F27a: Component**

  `FAILING_testDeleteAssuranceByOrderIdInvalidUUIDFormat()` → Component

  `FAILING_testDeleteAssuranceByIdInvalidUUIDFormat()` → Component

  `FAILING_testCreateNewAssuranceInvalidUUIDFormat()` → Component

  `FAILING_testFindAssuranceByIdInvalidUUIDFormat()` → Component

  `FAILING_testFindAssuranceByOrderIdInvalidUUIDFormat()` → Component

  `FAILING_testModifyAssuranceInvalidIdFormat()` → Component
  
- **F27b: Component**

  `FAILING_testDeleteSecurityConfigInvalidUUIDFormat()` → Component
  
- **F27c: Component**

  `FAILING_testDeleteUserByIdInvalidIdFormat()` → Component

  `FAILING_testCreateDefaultAuthUserIncorrectUUIDFormat()` → Component
  
- **F27d: Component**

  `FAILING_testDeleteFoodOrderIncorrectFormatId()` → Component
  
- **F27e: Component**

  `FAILING_testDeleteOrderIncorrectUUIDFormat()` → Component

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` → Component

  `FAILING_testGetOrderByIdIncorrectFormatId()` → Component

  `FAILING_testGetOrderPriceIncorrectFormatId()` → Component

  `FAILING_testModifyOrderIncorrectFormatId()` → Component

  `FAILING_testPayOrderIncorrectFormatId()` → Component
  
- **F27f: Component**

  `FAILING_testGetOrderPriceIncorrectFormatId()` → Component

  `FAILING_testDeleteOrderIncorrectFormatId()` → Component

  `FAILING_testCheckSecurityAboutOrderIncorrectFormatId()` → Component

  `FAILING_testGetOrderByIdIncorrectFormatId()` → Component

  `FAILING_testModifyOrderIncorrectFormatId()` → Component

  `FAILING_testPayOrderIncorrectFormatId()` → Component


# Dependency of Faults and Test Case Types


The combination of the test suites revealed that the test cases of the combined test suite fall into one of three categories: **Happy Path Test, Edge Case Test, and Syntactic Test**. To determine which faults were discovered by which type of test case, we first extracted the fault-uncovering test cases through a keyword-based search. Each test case was then classified into one of the three types. A fault was labeled as **Happy, Edge Case,** or **Syntactic** if all test cases uncovering this fault were of the same type. If tests of different types uncovered the same fault, we labeled this fault accordingly (e.g., F4a: Happy & Edge Case).

![Bildschirmfoto 2025-04-14 um 20 33 10](https://github.com/user-attachments/assets/2f65c052-339b-4153-821c-01fc297bb68e)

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