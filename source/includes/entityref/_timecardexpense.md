# TimecardExpense

An expense entered for a placement.

CRUD Access - CREATE, READ, UPDATE, DELETE

| **TimecardExpense field** | **Type** | **Description** | **Not null** | **Read-only** |
| --- | --- | --- | --- | --- |
| id | Integer | Unique identifier for this entity. | X | X |
| amount | BigDecimal | Expense amount. |  |  |
| comments | String | Comments. |  |  |
| dateAdded | Timestamp | Date and time this record was added. | X |  |
| dateExpensed | Timestamp | Date the expense was incurred. | X |  |
| fileExport | To-one association | The file export this record was part of. |  |  |
| invoice | To-one association | The invoice this expense is on. |  |  |
| invoiceItem | To-one association | The invoice item this record is billed on. |  |  |
| lastModifyingPerson | To-one association | The user who last modified this record. | X |  |
| migrateGUID | String (36) | Unused. |  |  |
| payClass | To-one association | The pay class this record uses. |  |  |
| placement | To-one association | The placement this record belongs to. | X |  |
| projectID | String (100) | Project identifier. |  |  |
| status | String (20) | Status of this expense entry. | X |  |
| timecard | To-one association | The timecard this record belongs to. |  |  |
