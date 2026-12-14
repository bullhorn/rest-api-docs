# Timecard

Time and expense entered for a placement over a date range. A timecard groups its time entries and expense entries.

CRUD Access - CREATE, READ, UPDATE

| **Timecard field** | **Type** | **Description** | **Not null** | **Read-only** |
| --- | --- | --- | --- | --- |
| id | Integer | Unique identifier for this entity. | X | X |
| comments | String | Comments. |  |  |
| dateAdded | Timestamp | Date and time this record was added. | X |  |
| dateBegin | Timestamp | First day of the period this timecard covers. | X |  |
| dateEnd | Timestamp | Last day of the period this timecard covers. | X |  |
| expenses | To-many association | The expense entries on this timecard. |  |  |
| externalID | Integer | Identifier of this timecard in an external system. |  |  |
| fileAttachments | To-many association | Files attached to this timecard. |  |  |
| invoice | To-one association | The invoice this record is on. |  |  |
| migrateGUID | String (36) | Unused. |  |  |
| placement | To-one association | The placement this record belongs to. | X |  |
| status | String (30) | Timecard status. |  |  |
| timecardBatch | To-one association | The timecard batch this timecard is in. |  |  |
| timeCardHistories | To-many association | The history of changes to this timecard. |  |  |
| timecardTimes | To-many association | The time entries on this timecard. |  |  |
| type | String (50) | Timecard type. |  |  |
