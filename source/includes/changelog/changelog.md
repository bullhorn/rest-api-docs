# REST API Change Log

This is where you can find a list of changes to the Bullhorn REST API. This change log was initiated with the 2024.5 release. Prior changes are not listed by release.

## December 2026 Release (2026.12)

| ADDED ```|``` [Pay and Bill - PlacementRateCardChangeRequest entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-placementratecardchangerequest) |

| ADDED ```|``` [PlacementRateCard placementRateCardChangeRequests field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-placementratecard) |

| ADDED ```|``` [Pay and Bill - PlacementRateCardChangeRequestSnapshot entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-placementratecardchangerequestsnapshot) |

| ADDED ```|``` [Pay and Bill - PlacementRateCardLineGroup entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-placementratecardlinegroup) |

| ADDED ```|``` [Placement rate card change request count fields](https://bullhorn.github.io/rest-api-docs/entityref.html#placement) |

| FIXED ```|``` [PlacementRateCardLineGroup isBase and placementRateCardVersion fields marked not null to match the entity contract](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-placementratecardlinegroup) |

| FIXED ```|``` Code examples on single-column pages no longer overlap the heading and text above them |

| ADDED ```|``` [ReportEditHistory and ReportEditHistoryFieldChange entities (GET /query/ReportEditHistory)](https://bullhorn.github.io/rest-api-docs/entityref.html#entity-edithistory) |

| ADDED ```|``` [User Types in Use service](https://bullhorn.github.io/rest-api-docs/index.html#get-services-user-types-in-use-persontype) |

| ADDED ```|``` [CorporateUser samlInfo issuer field](https://bullhorn.github.io/rest-api-docs/index.html#post-put-services-corporateuser) |

| ADDED ```|``` [Invoice entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#invoice) |

| ADDED ```|``` [InvoiceItem entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#invoiceitem) |

| ADDED ```|``` [Timecard entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#timecard) |

| ADDED ```|``` [TimecardExpense entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#timecardexpense) |

| ADDED ```|``` [TimecardPayClass entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#timecardpayclass) |

| ADDED ```|``` [TimecardTime entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#timecardtime) |

| ADDED ```|``` [FieldMapInstance administrative entity access](https://bullhorn.github.io/rest-api-docs/index.html#fieldmapinstance) |

| ADDED ```|``` [SectionFieldMapInstance administrative entity access](https://bullhorn.github.io/rest-api-docs/index.html#sectionfieldmapinstance) |

| ADDED ```|``` [UserSetting administrative entity access](https://bullhorn.github.io/rest-api-docs/index.html#usersetting) |

| ADDED ```|``` [PrivateLabelAttribute administrative entity access](https://bullhorn.github.io/rest-api-docs/index.html#privatelabelattribute) |

| ADDED ```|``` [CorporateUser delegations association example](https://bullhorn.github.io/rest-api-docs/index.html#example-corporateuser-delegations) |

| UPDATED ```|``` [CorporateUser service: email aliases and SSO identity providers](https://bullhorn.github.io/rest-api-docs/index.html#post-put-services-corporateuser) |

| ADDED ```|``` [MEMBER OF query example for CorporateUser delegations](https://bullhorn.github.io/rest-api-docs/index.html#not-member-of-only-for-to-many-properties) |

| ADDED ```|``` [Entity view layouts](https://bullhorn.github.io/rest-api-docs/index.html#get-layout-entity) |

| ADDED ```|``` [Email retrieval](https://bullhorn.github.io/rest-api-docs/index.html#get-email-id) |

| ADDED ```|``` [Email attachment retrieval](https://bullhorn.github.io/rest-api-docs/index.html#get-emailattachment-emailid-attachmentid) |

| ADDED ```|``` [Subscription event count](https://bullhorn.github.io/rest-api-docs/index.html#get-event-subscription-subscriptionid-count) |

| ADDED ```|``` [Candidate dedupe service](https://bullhorn.github.io/rest-api-docs/index.html#post-services-candidate-dedupe) |

| ADDED ```|``` [SSN search limit for search](https://bullhorn.github.io/rest-api-docs/index.html#get-search) |

| ADDED ```|``` [Differences from SOAP - PII access and PUT/POST](https://bullhorn.github.io/rest-api-docs/index.html#differences-from-soap) |

## June 2026 Release (2026.6)

| UPDATED ```|``` [Timesheet units field changed from Boolean to BigDecimal](https://bullhorn.github.io/rest-api-docs/entityref.html#timesheet) |

| ADDED ```|``` [Timesheet amount field](https://bullhorn.github.io/rest-api-docs/entityref.html#timesheet) |

| UPDATED ```|``` [PayBillCycle entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-paybillcycle) |

| FIXED ```|``` [PayBillCycle dateLastModified field marked not null to match the entity contract](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-paybillcycle) |

| FIXED ```|``` Corrected the swimlane placeholder in the curl examples for entity, file attachments, logout and options |

## May 2026 Release (2026.5)

| ADDED ```|``` [CorporateUserDelegation service DELETE](http://bullhorn.github.io/rest-api-docs/index.html#delete-services-corporateuser-corporateuserid-delegation-delegateid) |

| ADDED ```|``` [Pay and Bill - AccountingPeriodSetting entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-accountingperiodsetting) |

| UPDATED ```|``` [AccountingPeriod entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-accountingperiod) |

| ADDED ```|``` [Pay and Bill - InvoiceStatement entity reference page](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoicestatement) |

| ADDED ```|``` [InvoiceStatement finalizedSubtotal field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoicestatement) |

| ADDED ```|``` [InvoiceStatement finalizedTotal field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoicestatement) |

| ADDED ```|``` [InvoiceStatement invoiceStatementExportsBatches field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoicestatement) |

| ADDED ```|``` [InvoiceStatement isDeleted field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoicestatement) |

| ADDED ```|``` [InvoiceStatement rawInvoiceStatementNumber field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoicestatement) |

| UPDATED ```|``` [Resume parsedResumeFile workflow documentation](https://bullhorn.github.io/rest-api-docs/index.html#resume) |

| FIXED ```|``` Corrected phantom entity names and broken association references in Pay and Bill entity reference pages |

## December 2025 Release (2025.12)

| ADDED ```|``` [Candidate lastEmailReceivedDate field](https://bullhorn.github.io/rest-api-docs/entityref.html#candidate) |

| ADDED ```|``` [ClientContact lastEmailReceivedDate field](https://bullhorn.github.io/rest-api-docs/entityref.html#clientcontact) |

| ADDED ```|``` [Lead lastEmailReceivedDate field](https://bullhorn.github.io/rest-api-docs/entityref.html#lead) |

## October 2025 Release (2025.10)

| ADDED ```|``` [JobOrder screenerQuestionsStatus field](https://bullhorn.github.io/rest-api-docs/entityref.html#joborder) |

| ADDED ```|``` [JobSubmission screeningCompletedDateTime field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

| ADDED ```|``` [JobSubmission screeningDuration field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

| ADDED ```|``` [JobSubmission screeningFeedbackComment field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

| ADDED ```|``` [JobSubmission screeningFeedbackRating field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

| ADDED ```|``` [JobSubmission screeningScore field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

| ADDED ```|``` [JobSubmission screeningStatus field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

| ADDED ```|``` [JobSubmission screeningSummary field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

## July 2025 Release (2025.7)

| UPDATED ```|``` [ScreenerQuestion entity](https://bullhorn.github.io/rest-api-docs/entityref.html#screenerquestion) |

| ADDED ```|``` [JobOrderScreenerQuestion entity](https://bullhorn.github.io/rest-api-docs/entityref.html#joborderscreenerquestion) |

| ADDED ```|``` [JobOrder jobOrderScreenerQuestion field](https://bullhorn.github.io/rest-api-docs/entityref.html#joborder) |

## May 2025 Release (2025.5)

| ADDED ```|``` [DirectDepositAccountTypeLookup](http://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-directdepositaccounttypelookup) |

| UPDATED ```|``` [Candidate entity](https://bullhorn.github.io/rest-api-docs/entityref.html#candidate) |

| UPDATED ```|``` [File entity](https://bullhorn.github.io/rest-api-docs/entityref.html#file) |

| UPDATED ```|``` [GeneralLedgeAccount entity](https://bullhorn.github.io/rest-api-docs/entityref.html#generalledgeraccount) |

| ADDED ```|``` [JobOrder jobPostingURL field](https://bullhorn.github.io/rest-api-docs/entityref.html#joborder) |

| ADDED ```|``` [JobSubmission history field](https://bullhorn.github.io/rest-api-docs/entityref.html#jobsubmission) |

| UPDATED ```|``` [Placement entity](https://bullhorn.github.io/rest-api-docs/entityref.html#placement) |

| ADDED ```|``` [InvoiceTerm reports field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoiceterm) |

| ADDED ```|``` [InvoiceTermVersion reports field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-invoicetermversion) |

## March 2025 Release (2025.3)

| ADDED ```|``` [CustomerRequiredFieldMeta Service](http://bullhorn.github.io/rest-api-docs/index.html#post-services-customerrequiredfieldmeta) |

| ADDED ```|``` [PlacementCustomerRequiredField Service](http://bullhorn.github.io/rest-api-docs/index.html#post-services-placementcustomerrequiredfield) |

| ADDED ```|``` [JobCustomerRequiredField Service](http://bullhorn.github.io/rest-api-docs/index.html#post-services-jobcustomerrequiredfield) |

| ADDED ```|``` [PlacementCustomerRequiredFieldConfiguration version Service](http://bullhorn.github.io/rest-api-docs/index.html#post-services-placementcustomerrequiredfieldconfiguration) |

| ADDED ```|``` [JobCustomerRequiredFieldConfiguration version Service](http://bullhorn.github.io/rest-api-docs/index.html#post-services-jobCustomerrequiredfieldconfiguration) |

| ADDED ```|``` [CustomerRequiredFieldValueTypeLookup entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldvaluetypelookup) |

| ADDED ```|``` [CustomerRequiredFieldPlacementConfiguration entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldplacementconfiguration) |

| ADDED ```|``` [CustomerRequiredFieldJobConfiguration entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldjobconfiguration) |

| ADDED ```|``` [BillMasterCustomerRequiredField entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-billmastercustomerrequiredField) |

| UPDATED ```|``` [CustomerRequiredFieldMeta entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldmeta) |

| UPDATED ```|``` [CustomerRequiredFieldOption entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldoption) |

| UPDATED ```|``` [CustomerRequiredFieldConfiguration entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldconfiguration) |

| UPDATED ```|``` [CustomerRequiredFieldConfigurationVersion entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldconfigurationversion) |

| UPDATED ```|``` [CustomerRequiredFieldConfigurationVersionOption entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-customerrequiredfieldconfigurationversionoption) |

| ADDED ```|``` [Data Hub Reference Guide](https://bullhorn.github.io/rest-api-docs/datahubref.html) |


## February 2025 Release (2025.2)

| ADDED ```|``` [ScreenerQuestion entity](https://bullhorn.github.io/rest-api-docs/entityref.html#screenerquestion) |

## January 2025 Release (2025.1)

| UPDATED ```|``` [TimeLaborEvalRule countryId field](https://bullhorn.github.io/rest-api-docs/entityref.html#timelaborevalrule) |

## December 2024 Release (2024.12)

| ADDED ```|``` [CorporateUserDelegation service PUT](http://bullhorn.github.io/rest-api-docs/index.html#put-services-corporateuser-corporateuserid-delegation) |

## November 2024 Release (2024.11)

| ADDED ```|``` [CorporateUser service POST](http://bullhorn.github.io/rest-api-docs/index.html#post-put-services-corporateuser) |

| ADDED ```|``` [CorporateUser service PUT](http://bullhorn.github.io/rest-api-docs/index.html#post-put-services-corporateuser) |

| ADDED ```|``` [DirectDepositAccount allocationMethod field](http://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-directdepositaccount) |

| UPDATED ```|``` [PlacementChangeRequest approve service](http://bullhorn.github.io/rest-api-docs/#post-services-placementchangerequest-approve) |

| ADDED ```|``` [BillableCharge service POST](http://bullhorn.github.io/rest-api-docs/index.html#post-services-billablecharge) |

| ADDED ```|``` [BillableCharge service PUT](http://bullhorn.github.io/rest-api-docs/index.html#put-services-billablecharge) |

| ADDED ```|``` [BillMaster customerRequiredFields field](http://bullhorn.github.io/rest-api-docs/entityref.html#billmaster) |

## October 2024 Release (2024.10)
| ADDED ```|``` [Candidate parsedResumeFile field](https://bullhorn.github.io/rest-api-docs/entityref.html#candidate) |

## September 2024 Release (2024.9)

| ADDED ```|``` [DirectDepositAccount isDeleted, deletedByUserID fields](http://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-directdepositaccount) |

| ADDED ```|``` [Timesheet approvingClientContact, backupApprovingClientContact, dateAdded, dateLastModified, endDate, evaluationState, externalSource, isPreEvaluated, isWorkFromHome, lastTimeSheetVersion, timeAndExpenseBranch, timeSheetEntryApprovalStatusLogID fields](http://bullhorn.github.io/rest-api-docs/entityref.html#timesheet) |

| ADDED ```|``` [TimesheetEntry timeLaborCalcTypeLookup field](http://bullhorn.github.io/rest-api-docs/entityref.html#timesheetentry) |

## August 2024 Release (2024.8)

| ADDED ```|``` [TimesheetEntry approvedBy, billRate, customerRequiredFields, dateAdded, dateLastModified, payRate, timesheetEntryApprovalStatusLogEntry fields](http://bullhorn.github.io/rest-api-docs/entityref.html#timesheetentry) |

## July 2024 Release (2024.7)

| ADDED ```|``` [JobOrder isWorkFromHome field](http://bullhorn.github.io/rest-api-docs/entityref.html#joborder) |

| ADDED ```|``` [Placement isWorkFromHome field](http://bullhorn.github.io/rest-api-docs/entityref.html#placement) |

## June 2024 Release (2024.6)

| ADDED ```|``` [SalesTaxRate externalID field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-salestaxrate) |

| ADDED ```|``` [AccountingPeriod entity](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-accountingperiod) |

| ADDED ```|``` [BillableCharge minAccountingPeriod, maxAccountingPeriod, transactionAccountingPeriods fields](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-billablecharge) |

| ADDED ```|``` [PayableCharge minAccountingPeriod, maxAccountingPeriod, transactionAccountingPeriods fields](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-payablecharge) |

| ADDED ```|``` [BillMasterTransaction accountingPeriod, editHistories, and isCustomRate fields](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-billmastertransaction) |

| ADDED ```|``` [PayMasterTransaction accountingPeriod, editHistories, and isCustomRate fields](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-paymastertransaction) |

## May 2024 Release (2024.5)

| ADDED ```|``` [BillMaster addedByUser field](https://bullhorn.github.io/rest-api-docs/entityref.html#pay-and-bill-billmaster) |
