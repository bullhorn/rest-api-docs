# TimecardPayClass

A pay class that time and expense entries can use, such as regular or overtime hours. Pay classes belong to a private label and can only be read.

CRUD Access - READ

| **TimecardPayClass field** | **Type** | **Description** | **Not null** | **Read-only** |
| --- | --- | --- | --- | --- |
| id | Integer | Unique identifier for this entity. | X | X |
| billRateField | String (30) | Name of the field the bill rate comes from. |  | X |
| classType | String (10) | Type of pay class. | X | X |
| clientMarkupFactor | Double | Markup factor applied to the client bill rate. |  | X |
| display | String (100) | Name shown for the pay class. |  | X |
| enabled | Boolean | Indicates whether the pay class is enabled. |  | X |
| excludeFromInvoicing | Integer | Indicates whether hours in this pay class are left off invoices. |  | X |
| excludeFromPayrolling | Integer | Indicates whether hours in this pay class are left out of payroll. |  | X |
| isRegularHoursClass | Boolean | Indicates whether this is the regular hours pay class. |  | X |
| markupFactor | Double | Markup factor applied to the pay rate. | X | X |
| name | String (100) | Name of the pay class. | X | X |
| payRateField | String (30) | Name of the field the pay rate comes from. |  | X |
| privateLabel | To-one association | The private label this pay class belongs to. | X | X |
| sortOrder | Integer | Order in which the pay class is listed. | X | X |
