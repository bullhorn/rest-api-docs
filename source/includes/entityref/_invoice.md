# Invoice

A bill for a client corporation. An invoice has line items and can include timecards, time entries and expense entries.

CRUD Access - CREATE, READ, UPDATE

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
            <th>Invoice fields</th>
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
            <td>amountPaid</td>
            <td>BigDecimal</td>
            <td>Amount paid so far.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>clientCorporation</td>
            <td>To-one association</td>
            <td>The client corporation this invoice is for.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>comments</td>
            <td>String</td>
            <td>Comments.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>costCenter</td>
            <td>String (100)</td>
            <td>Cost center.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>dateAdded</td>
            <td>Timestamp</td>
            <td>Date and time this record was added.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>dateBegin</td>
            <td>Timestamp</td>
            <td>First day of the period this invoice covers.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>dateDue</td>
            <td>Timestamp</td>
            <td>Date the invoice is due.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>dateEnd</td>
            <td>Timestamp</td>
            <td>Last day of the period this invoice covers.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>dateExported</td>
            <td>Timestamp</td>
            <td>Date and time this record was exported.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>dateInvoice</td>
            <td>Timestamp</td>
            <td>Date of the invoice.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>dateLastModified</td>
            <td>Timestamp</td>
            <td>Date and time this invoice was last modified.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>fileExport</td>
            <td>To-one association</td>
            <td>The file export this record was part of.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>invoiceBatch</td>
            <td>To-one association</td>
            <td>The invoice batch this invoice is in.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>invoiceItems</td>
            <td>To-many association</td>
            <td>The line items on this invoice.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>isDeleted</td>
            <td>Boolean</td>
            <td>Indicates whether the invoice has been deleted.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>isExported</td>
            <td>Boolean</td>
            <td>Indicates whether the invoice has been exported.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>migrateGUID</td>
            <td>String (36)</td>
            <td>Unused.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>outstandingBalance</td>
            <td>BigDecimal</td>
            <td>Amount still owed.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>placements</td>
            <td>To-many association</td>
            <td>The placements on this invoice.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>recipientUserID</td>
            <td>Integer</td>
            <td>Identifier of the user the invoice is sent to.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>status</td>
            <td>String (30)</td>
            <td>Invoice status.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>terms</td>
            <td>String (100)</td>
            <td>Payment terms.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>timecardBatches</td>
            <td>To-many association</td>
            <td>The timecard batches on this invoice.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>timecardExpenses</td>
            <td>To-many association</td>
            <td>The expense entries on this invoice.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>timecards</td>
            <td>To-many association</td>
            <td>The timecards on this invoice.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>timecardTimes</td>
            <td>To-many association</td>
            <td>The time entries on this invoice.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>user</td>
            <td>To-one association</td>
            <td>The corporate user who owns this invoice.</td>
            <td>X</td>
            <td></td>
        </tr>
    </tbody>
</table>

