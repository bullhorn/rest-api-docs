# InvoiceItem

A line item on an invoice.

CRUD Access - CREATE, READ, UPDATE, DELETE

<table>
    <colgroup>
        <col width="20%" />
        <col width="20%" />
        <col width="20%" />
        <col width="20%" />
        <col width="20%" />
    </colgroup>
    <thead>
        <tr class="header">
            <th>InvoiceItem fields</th>
            <th>Type</th>
            <th>Description</th>
            <th>Not null</th>
            <th>Read-only</th>
        </tr>
    </thead>
    <tbody>
        <tr class="even">
            <td>id</td>
            <td>Integer</td>
            <td>Unique identifier for this entity.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>dateAdded</td>
            <td>Timestamp</td>
            <td>Date and time this record was added.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>description</td>
            <td>String</td>
            <td>Description of the item.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>invoice</td>
            <td>To-one association</td>
            <td>The invoice this item is on.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>migrateGUID</td>
            <td>String (36)</td>
            <td>Unused.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>payPeriod</td>
            <td>String (30)</td>
            <td>Pay period this item covers.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>placement</td>
            <td>To-one association</td>
            <td>The placement this item is for.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>quantity</td>
            <td>Double</td>
            <td>Quantity billed.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>rate</td>
            <td>BigDecimal</td>
            <td>Rate billed per unit.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>taxRate</td>
            <td>Double</td>
            <td>Tax rate applied to this item.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>timecardExpenses</td>
            <td>To-many association</td>
            <td>The expense entries billed on this item.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>timecardTimes</td>
            <td>To-many association</td>
            <td>The time entries billed on this item.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>unit</td>
            <td>String (50)</td>
            <td>Unit of measure.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>unitOld</td>
            <td>String (20)</td>
            <td>Unit of measure (legacy value).</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>wasManuallyCreated</td>
            <td>Boolean</td>
            <td>Indicates whether the item was created by hand.</td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>
