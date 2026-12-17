# Pay and Bill - PlacementRateCardChangeRequestSnapshot

A saved copy of a rate card version that belongs to a [PlacementRateCardChangeRequest](#pay-and-bill-placementratecardchangerequest). A change request keeps an ordered history of snapshots: the rate card version as it was when the request was created, then each proposed version sent in the request's `latestSnapshot` field.

The system creates snapshots when a change request is created, and again whenever an update sends a `latestSnapshot` that differs from the most recent snapshot. The most recent snapshot is the one merged into the rate card on approval. Create and change snapshots through the change request's `latestSnapshot` field rather than writing to this entity directly.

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
            <th>PlacementRateCardChangeRequestSnapshot fields</th>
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
            <td>addedByUser</td>
            <td>To-one association</td>
            <td>Person who saved the snapshot. Set by the system to the user making the change request call.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>dateAdded</td>
            <td>Timestamp</td>
            <td>Date the snapshot was saved.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>diff</td>
            <td>String (2147483647)</td>
            <td>Reserved. Not populated by the API.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>originalEntityDateLastModified</td>
            <td>Timestamp</td>
            <td>Reserved. The API does not set this field, so it holds the date the snapshot was saved.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>placementRateCardChangeRequest</td>
            <td>To-one association</td>
            <td>The PlacementRateCardChangeRequest this snapshot belongs to. Cannot be changed after create.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>snapshot</td>
            <td>String (2147483647)</td>
            <td>The rate card version as a JSON string, in the same shape as the change request's <code>latestSnapshot</code>: <code>versionID</code>, <code>effectiveDate</code>, <code>effectiveEndDate</code> and <code>placementRateCardLineGroups</code>, each with its <code>placementRateCardLines</code>.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>snapshotInstanceID</td>
            <td>Integer</td>
            <td>Position of the snapshot in the change request's history. 1 is the rate card version as it was when the request was created, 2 is the first proposed version, and each later proposed version adds 1.</td>
            <td>X</td>
            <td></td>
        </tr>
    </tbody>
</table>
