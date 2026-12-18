# Timecard

Time and expense entered for a placement over a date range. A timecard groups its time entries and expense entries.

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
            <th>Timecard fields</th>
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
            <td>comments</td>
            <td>String</td>
            <td>Comments.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>dateAdded</td>
            <td>Timestamp</td>
            <td>Date and time this record was added.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>dateBegin</td>
            <td>Timestamp</td>
            <td>First day of the period this timecard covers.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>dateEnd</td>
            <td>Timestamp</td>
            <td>Last day of the period this timecard covers.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>expenses</td>
            <td>To-many association</td>
            <td>The expense entries on this timecard.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>externalID</td>
            <td>Integer</td>
            <td>Identifier of this timecard in an external system.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>fileAttachments</td>
            <td>To-many association</td>
            <td>Files attached to this timecard.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>invoice</td>
            <td>To-one association</td>
            <td>The invoice this record is on.</td>
            <td></td>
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
            <td>placement</td>
            <td>To-one association</td>
            <td>The placement this record belongs to.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>status</td>
            <td>String (30)</td>
            <td>Timecard status.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>timecardBatch</td>
            <td>To-one association</td>
            <td>The timecard batch this timecard is in.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>timeCardHistories</td>
            <td>To-many association</td>
            <td>The history of changes to this timecard.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>timecardTimes</td>
            <td>To-many association</td>
            <td>The time entries on this timecard.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>type</td>
            <td>String (50)</td>
            <td>Timecard type.</td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

