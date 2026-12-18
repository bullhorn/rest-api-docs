# TimecardExpense

An expense entered for a placement.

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
            <th>TimecardExpense fields</th>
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
            <td>amount</td>
            <td>BigDecimal</td>
            <td>Expense amount.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>comments</td>
            <td>String</td>
            <td>Comments.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>dateAdded</td>
            <td>Timestamp</td>
            <td>Date and time this record was added.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>dateExpensed</td>
            <td>Timestamp</td>
            <td>Date the expense was incurred.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>fileExport</td>
            <td>To-one association</td>
            <td>The file export this record was part of.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>invoice</td>
            <td>To-one association</td>
            <td>The invoice this expense is on.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>invoiceItem</td>
            <td>To-one association</td>
            <td>The invoice item this record is billed on.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>lastModifyingPerson</td>
            <td>To-one association</td>
            <td>The user who last modified this record.</td>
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
            <td>payClass</td>
            <td>To-one association</td>
            <td>The pay class this record uses.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>placement</td>
            <td>To-one association</td>
            <td>The placement this record belongs to.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>projectID</td>
            <td>String (100)</td>
            <td>Project identifier.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>status</td>
            <td>String (20)</td>
            <td>Status of this expense entry.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>timecard</td>
            <td>To-one association</td>
            <td>The timecard this record belongs to.</td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

