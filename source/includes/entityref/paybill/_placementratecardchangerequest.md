# Pay and Bill - PlacementRateCardChangeRequest

A proposed change to a [PlacementRateCard](#pay-and-bill-placementratecard) that goes through review before it takes effect. The request holds a snapshot of the proposed rate card version (line groups, lines, rates and effective date). The live rate card does not change until the request is approved; on approval, the snapshot is merged into the rate card and the new rates flow down the same way they would after a direct rate card edit.

CRUD Access - CREATE, READ, UPDATE, DELETE

Entitlements - Add Placement Rate Card Change Request, View Any Placement Rate Card Change Request, View Department Placement Rate Card Change Request, Edit Any Placement Rate Card Change Request, Edit Department Placement Rate Card Change Request, Approve Placement Rate Card Change Request, Delete Placement Rate Card Change Request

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
            <th>PlacementRateCardChangeRequest fields</th>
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
            <td>approverComment</td>
            <td>String (2147483647)</td>
            <td>Comment from the reviewer, typically explaining an approval, rejection or revision request.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>approvingUser</td>
            <td>To-one association</td>
            <td>CorporateUser who approved or rejected the request. Set by the system when the status changes to Approved or Rejected; any value sent in a request is ignored.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>candidate</td>
            <td>To-one association</td>
            <td>Candidate on the placement that owns the rate card.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>dateAdded</td>
            <td>Timestamp</td>
            <td>Date the request was created.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>dateApproved</td>
            <td>Timestamp</td>
            <td>Date the request was approved or rejected. Set by the system.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>dateLastModified</td>
            <td>Timestamp</td>
            <td>Date the request was last modified.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>description</td>
            <td>String (255)</td>
            <td>Free-text description of the requested change.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>employmentType</td>
            <td>String (2147483647)</td>
            <td>Employment type of the placement that owns the rate card.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>firstSnapshot</td>
            <td>To-one association</td>
            <td>PlacementRateCardChangeRequestSnapshot holding the rate card version as it was when the request was created.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>isApproved</td>
            <td>Boolean</td>
            <td>Set to true by the system when the request is approved.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>jobOrder</td>
            <td>To-one association</td>
            <td>JobOrder of the placement that owns the rate card.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>latestSnapshot</td>
            <td>To-one association</td>
            <td>PlacementRateCardChangeRequestSnapshot holding the proposed rate card version. On create and update, send the proposed version as a JSON object in this field (see <a href="#creating-a-placementratecardchangerequest">Creating a PlacementRateCardChangeRequest</a>). On read, it returns the most recent snapshot. This is the snapshot that is merged into the rate card on approval.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>owner</td>
            <td>To-one association</td>
            <td>CorporateUser who owns the job order of the placement that owns the rate card. This is not the user who created the request; see requestingUser.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>placement</td>
            <td>To-one association</td>
            <td>Placement that owns the rate card.</td>
            <td></td>
            <td>X</td>
        </tr>
        <tr class="odd">
            <td>placementRateCard</td>
            <td>To-one association</td>
            <td>The PlacementRateCard this request changes. Required on create and cannot be changed afterward. The rate card must be active.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="even">
            <td>placementRateCardChangeRequestStatusLookup</td>
            <td>To-one association</td>
            <td>PlacementRateCardChangeRequestStatusLookup for the request's status. Required on create. Setting it to Approved (5) or Rejected (4) completes the request. See <a href="#placementratecardchangerequest-statuses">PlacementRateCardChangeRequest statuses</a>.</td>
            <td>X</td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>requestingCustomDate1-3</td>
            <td>Timestamp</td>
            <td>Configurable date fields that can be used to store custom data depending on the needs of a particular deployment.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>requestingCustomFloat1-3</td>
            <td>Double</td>
            <td>Configurable numeric fields that can be used to store custom data depending on the needs of a particular deployment.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>requestingCustomInt1-3</td>
            <td>Integer</td>
            <td>Configurable numeric fields that can be used to store custom data depending on the needs of a particular deployment.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="even">
            <td>requestingCustomText1-20</td>
            <td>String (100)</td>
            <td>Configurable text fields that can be used to store custom data depending on the needs of a particular deployment.</td>
            <td></td>
            <td></td>
        </tr>
        <tr class="odd">
            <td>requestingUser</td>
            <td>To-one association</td>
            <td>CorporateUser who created the request. Set by the system to the user making the create call. This user is treated as the record owner for entitlement checks.</td>
            <td>X</td>
            <td>X</td>
        </tr>
        <tr class="even">
            <td>snapshots</td>
            <td>To-many association</td>
            <td>All <a href="#pay-and-bill-placementratecardchangerequestsnapshot">PlacementRateCardChangeRequestSnapshot</a> records for the request, in order. Each snapshot stores the rate card version as JSON in its <code>snapshot</code> field.</td>
            <td></td>
            <td>X</td>
        </tr>
    </tbody>
</table>

## PlacementRateCardChangeRequest statuses

Status is set through `placementRateCardChangeRequestStatusLookup.id`.

| id | Status | Notes |
|----|--------|-------|
| 1 | Draft | In progress. |
| 2 | RequestRevision | In progress. The reviewer has sent the request back for changes. |
| 3 | Submitted | In progress. Ready for review. |
| 4 | Rejected | Final. The rate card is not changed. |
| 5 | Approved | Final. The latest snapshot is merged into the rate card. |
| 6 | ConflictWithOriginalRateCard | Final. Set by the system when the rate card is edited directly while the request is in progress. |

Requests in a final status (Approved, Rejected or ConflictWithOriginalRateCard) can no longer be updated.

## Creating a PlacementRateCardChangeRequest

Send the rate card, a status, and the proposed rate card version in `latestSnapshot`:

```
PUT {corpToken}/entity/PlacementRateCardChangeRequest
```

```json
{
    "placementRateCard": { "id": 123 },
    "placementRateCardChangeRequestStatusLookup": { "id": 3 },
    "description": "Bill rate increase for 2027",
    "latestSnapshot": {
        "versionID": 456,
        "effectiveDate": "2027-01-04",
        "placementRateCardLineGroups": [
            {
                "id": 789,
                "isBase": true,
                "earnCodeGroup": { "id": 1 },
                "placementRateCardLines": [
                    {
                        "id": 1011,
                        "earnCode": { "id": 1 },
                        "payRate": 30.00,
                        "billRate": 50.00
                    }
                ]
            }
        ]
    }
}
```

The `latestSnapshot` object uses the same shape as a PlacementRateCard version: `versionID`, `effectiveDate`, `effectiveEndDate`, and `placementRateCardLineGroups`, each with its `placementRateCardLines`. The simplest way to build it is to read the current rate card version with those fields, then change the rates you need.

- `versionID` is required on create. It must be the ID of an existing version of the rate card, and it identifies the version the change is based on. The system saves that version as the request's first snapshot and your payload as the second.
- `effectiveDate` must be in `yyyy-MM-dd` format. It decides what approval does (see below).
- On a later update, a new snapshot is saved only if the `latestSnapshot` you send differs from the most recent one.

Only one in-progress request (Draft, RequestRevision or Submitted) is allowed per rate card at a time. Creating a second one fails with HTTP 405 and the ID of the existing request. Creating a request for a rate card that is not active also fails with HTTP 405.

## Approving or rejecting a PlacementRateCardChangeRequest

To approve, set the status to Approved (5). To reject, set it to Rejected (4):

```
POST {corpToken}/entity/PlacementRateCardChangeRequest/{id}
```

```json
{
    "placementRateCardChangeRequestStatusLookup": { "id": 5 },
    "approverComment": "Approved per client agreement"
}
```

On approval, the system sets `isApproved`, `dateApproved` and `approvingUser`, merges `latestSnapshot` into the rate card, and runs the rate flowdown. How the snapshot is merged depends on its `effectiveDate` compared with the version named by `versionID`:

- **Same effective date:** that version is updated in place.
- **Earlier effective date, and that version is the rate card's first version:** the first version is updated and its effective date moves back. No new version is created.
- **Any other effective date:** a new rate card version is created with that effective date. If the rate card already has a version with that effective date, approval fails with HTTP 400.

On rejection, the system sets `dateApproved` and `approvingUser`. The rate card is not changed.

A request can also be created directly in the Approved status, in which case it is applied in the same call.

<aside class="notice">The user approving the request does not need separate edit entitlements on the rate card. The approval applies the rate card changes on that user's behalf. All PlacementRateCardChangeRequest operations require the WFR OAuth feature on the API credentials.</aside>

<aside class="warning">Any direct edit to the rate card while a request is in progress moves that request to ConflictWithOriginalRateCard (6), and it can no longer be approved. Create a new request based on the updated rate card instead.</aside>
