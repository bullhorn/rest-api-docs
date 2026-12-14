# Invoice

A bill for a client corporation. An invoice has line items and can include timecards, time entries and expense entries.

CRUD Access - CREATE, READ, UPDATE

| **Invoice field** | **Type** | **Description** | **Not null** | **Read-only** |
| --- | --- | --- | --- | --- |
| id | Integer | Unique identifier for this entity. | X | X |
| amountPaid | BigDecimal | Amount paid so far. | X |  |
| clientCorporation | To-one association | The client corporation this invoice is for. |  |  |
| comments | String | Comments. |  |  |
| costCenter | String (100) | Cost center. |  |  |
| dateAdded | Timestamp | Date and time this record was added. | X | X |
| dateBegin | Timestamp | First day of the period this invoice covers. |  |  |
| dateDue | Timestamp | Date the invoice is due. |  |  |
| dateEnd | Timestamp | Last day of the period this invoice covers. |  |  |
| dateExported | Timestamp | Date and time this record was exported. |  |  |
| dateInvoice | Timestamp | Date of the invoice. |  |  |
| dateLastModified | Timestamp | Date and time this invoice was last modified. | X | X |
| fileExport | To-one association | The file export this record was part of. |  |  |
| invoiceBatch | To-one association | The invoice batch this invoice is in. |  |  |
| invoiceItems | To-many association | The line items on this invoice. |  |  |
| isDeleted | Boolean | Indicates whether the invoice has been deleted. | X |  |
| isExported | Boolean | Indicates whether the invoice has been exported. | X |  |
| migrateGUID | String (36) | Unused. |  |  |
| outstandingBalance | BigDecimal | Amount still owed. |  |  |
| placements | To-many association | The placements on this invoice. |  |  |
| recipientUserID | Integer | Identifier of the user the invoice is sent to. |  |  |
| status | String (30) | Invoice status. | X |  |
| terms | String (100) | Payment terms. |  |  |
| timecardBatches | To-many association | The timecard batches on this invoice. |  |  |
| timecardExpenses | To-many association | The expense entries on this invoice. |  |  |
| timecards | To-many association | The timecards on this invoice. |  |  |
| timecardTimes | To-many association | The time entries on this invoice. |  |  |
| user | To-one association | The corporate user who owns this invoice. | X |  |
