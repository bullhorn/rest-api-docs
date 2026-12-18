# TimecardTime

Hours worked on a placement on one date, with the rates used to pay and bill them.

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
            <th>TimecardTime fields</th>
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
            <td>breakEnd</td>
            <td>Timestamp</td>
            <td>Time the break ended.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>breakStart</td>
            <td>Timestamp</td>
            <td>Time the break started.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>clientBillRate</td>
            <td>BigDecimal</td>
            <td>Bill rate charged to the client for this time entry.</td>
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
            <td>dateWorked</td>
            <td>Timestamp</td>
            <td>Date the hours were worked.</td>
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
            <td>hours</td>
            <td>Double</td>
            <td>Number of hours worked.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>invoice</td>
            <td>To-one association</td>
            <td>The invoice this time entry is on.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>invoiceItem</td>
            <td>To-one association</td>
            <td>The invoice item this record is billed on.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>lastModifyingPerson</td>
            <td>To-one association</td>
            <td>The user who last modified this record.</td>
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
            <td>minutesBreak</td>
            <td>Integer</td>
            <td>Number of minutes of break taken.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>payClass</td>
            <td>To-one association</td>
            <td>The pay class this record uses.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>payRate</td>
            <td>BigDecimal</td>
            <td>Pay rate for this time entry.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>placement</td>
            <td>To-one association</td>
            <td>The placement this record belongs to.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>projectCode</td>
            <td>String (30)</td>
            <td>Project code.</td>
            <td></td>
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
            <td>String (30)</td>
            <td>Status of this time entry.</td>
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
        <tr class="odd">
            <td>timeIn</td>
            <td>Timestamp</td>
            <td>Time the work started.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>timeOut</td>
            <td>Timestamp</td>
            <td>Time the work ended.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>workersCompensationRate</td>
            <td>Double</td>
            <td>Workers' compensation rate applied to this time entry.</td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

