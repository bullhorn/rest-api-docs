# InvoiceItem

A line item on an invoice.

CRUD Access - CREATE, READ, UPDATE, DELETE

| **InvoiceItem field** | **Type** | **Description** | **Not null** | **Read-only** |
| --- | --- | --- | --- | --- |
| id | Integer | Unique identifier for this entity. | X | X |
| dateAdded | Timestamp | Date and time this record was added. |  |  |
| description | String | Description of the item. |  |  |
| invoice | To-one association | The invoice this item is on. | X |  |
| migrateGUID | String (36) | Unused. |  |  |
| payPeriod | String (30) | Pay period this item covers. |  |  |
| placement | To-one association | The placement this item is for. |  |  |
| quantity | Double | Quantity billed. | X |  |
| rate | BigDecimal | Rate billed per unit. | X |  |
| taxRate | Double | Tax rate applied to this item. |  |  |
| timecardExpenses | To-many association | The expense entries billed on this item. |  |  |
| timecardTimes | To-many association | The time entries billed on this item. |  |  |
| unit | String (50) | Unit of measure. | X |  |
| unitOld | String (20) | Unit of measure (legacy value). | X |  |
| wasManuallyCreated | Boolean | Indicates whether the item was created by hand. |  |  |
