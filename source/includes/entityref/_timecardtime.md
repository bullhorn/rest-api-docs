# TimecardTime

Hours worked on a placement on one date, with the rates used to pay and bill them.

CRUD Access - CREATE, READ, UPDATE, DELETE

| **TimecardTime field** | **Type** | **Description** | **Not null** | **Read-only** |
| --- | --- | --- | --- | --- |
| id | Integer | Unique identifier for this entity. | X | X |
| breakEnd | Timestamp | Time the break ended. |  |  |
| breakStart | Timestamp | Time the break started. |  |  |
| clientBillRate | BigDecimal | Bill rate charged to the client for this time entry. |  |  |
| comments | String | Comments. |  |  |
| dateAdded | Timestamp | Date and time this record was added. | X |  |
| dateWorked | Timestamp | Date the hours were worked. | X |  |
| fileExport | To-one association | The file export this record was part of. |  |  |
| hours | Double | Number of hours worked. | X |  |
| invoice | To-one association | The invoice this time entry is on. |  |  |
| invoiceItem | To-one association | The invoice item this record is billed on. |  |  |
| lastModifyingPerson | To-one association | The user who last modified this record. | X |  |
| migrateGUID | String (36) | Unused. |  |  |
| minutesBreak | Integer | Number of minutes of break taken. |  |  |
| payClass | To-one association | The pay class this record uses. | X |  |
| payRate | BigDecimal | Pay rate for this time entry. |  |  |
| placement | To-one association | The placement this record belongs to. | X |  |
| projectCode | String (30) | Project code. |  |  |
| projectID | String (100) | Project identifier. |  |  |
| status | String (30) | Status of this time entry. | X |  |
| timecard | To-one association | The timecard this record belongs to. |  |  |
| timeIn | Timestamp | Time the work started. |  |  |
| timeOut | Timestamp | Time the work ended. |  |  |
| workersCompensationRate | Double | Workers' compensation rate applied to this time entry. |  |  |
