# events

## <span class="tag">GET</span> /event/subscription

``` shell
curl https://rest{swimlane#}.bullhornstaffing.com/rest-services/e999/event/subscription/Abcde?maxEvents=100

# Example Response
{{
    "requestId": 1,
    "events": [
        {
            "eventId": "ID:JBM-40000517",
            "eventType": "ENTITY",
            "eventTimestamp": 1495559294820,
            "eventMetadata": {
                "PERSON_ID": "1314",
                "TRANSACTION_ID": "c8d8f9ea-5ae6-4346-831c-29b91fcb703d"
            },
            "entityName": "ClientContact",
            "entityId": 8592,
            "entityEventType": "UPDATED",
            "updatedProperties": [
                "username",
                "password"
            ]
        }
    ]
}
```

Lets you get entity events, field map change events, and job match search events.

### HTTP Request

`{corpToken}/event/subscription/{subscriptionId}`

Parameter | Required | Description
------ | -------- | -----
maxEvents | yes | Integer specifying the maximum number of events to be returned.
requestId | no | Integer specifying an event requestId. Lets you reget events.
BhRestToken | no | Token that represents a session established by the login process. Must be sent with all subsequent requests to the API. The session key can be provided in the BhRestToken query string, a cookie, or an HTTP header.

### HTTP Response

Field | Description
------ | -----
eventID | Unique identifier for the event.
eventMetaData | Contains metadatata key/value pairs. PERSON_ID: User associated with the event. TRANSACTION_ID: For entities that have edit history, a TRANSACTION_ID represents a specific change that happened in the Bullhorn system, triggering an event in the subscription queue. TRANSACTION_IDs are returned as part of the subscription event data and can be used to associate a specific event to the state of a record at that stage.
eventTimestamp |The date and time at which the event occurred.
entityEventType | Integer specifying the maximum number of events to be returned.
eventType | Always "ENTITY" for entity events.
entityID | The unique identifier for the entity instance that was affected.
entityName | The name of the entity that was affected.
updatedProperties | If the event type is UPDATED, this parameter indicates which properties of the entity were modified.

## <span class="tag">GET</span> /event/subscription/lastRequestId

``` shell
curl https://rest{swimlane#}.bullhornstaffing.com/rest-services/e999/event/subscriptioN/Abcde/lastRequestId

# Example Response
{'result': 1}
```

Lets you get entity events, field map change events, and job match search events.

### HTTP Request

`{corpToken}/event/subscription/{subscriptionId}/lastRequestId`

Parameter | Required | Description
------ | -------- | -----
BhRestToken | no | Token that represents a session established by the login process. Must be sent with all subsequent requests to the API. The session key can be provided in the BhRestToken query string, a cookie, or an HTTP header. 

## <span class="tag">GET</span> /event/subscription/{subscriptionId}/count

``` shell
curl https://rest.bullhornstaffing.com/rest-services/e999/event/subscription/Abcde/count

# Example Response
{
    "count": 42,
    "capped": false
}
```

Returns the number of events waiting in a subscription. It is the REST equivalent of the SOAP `eventsCount` operation. The call does not return or remove any events. You can use it to decide whether to fetch events, or to monitor how far behind a consumer is.

The count can be approximate. When a subscription holds a very large number of events, the count stops at a limit and `capped` is `true`. In that case `count` is a lower bound: the subscription has at least that many events.

### HTTP Request

`{corpToken}/event/subscription/{subscriptionId}/count`

Parameter | Required | Description
------ | -------- | -----
BhRestToken | no | Token that represents a session established by the login process. Must be sent with all subsequent requests to the API. The session key can be provided in the BhRestToken query string, a cookie, or an HTTP header.

### HTTP Response

Field | Description
----- | -----------
count | The number of events in the subscription. A lower bound when `capped` is `true`.
capped | `true` if the count reached its limit and the subscription holds more events than `count`. `false` if `count` is the full number of events.

### Errors

Status | Description
------ | -----------
400 | The request used a method other than GET.
404 | The subscription does not exist, or is not available to your corporation.
503 | The count is temporarily unavailable, or could not be prepared for this subscription. Try again later.
504 | Counting the events took too long. Try again later.
500 | An unexpected error occurred while counting events.

## <span class="tag">PUT</span> /event/subscription

``` shell
curl -X PUT \
     -H "Content-Type: application/json" \
     https://rest{swimlane#}.bullhornstaffing.com/rest-services/e999/event/subscription/Abcde?type=entity&names=Candidate
&eventTypes=INSERTED,UPDATED,DELETED

# Example Response
{'lastRequestId': 0,
 'subscriptionId': 'abcde',
 'createdOn': 1335285871323,
 'jmsSelector': "JMSType='ENTITY' AND BhCorpId=44 AND BhEntityName='Candidate' AND BhEntityEventType IN ('UPDATED','INSERTED','DELETED')"}

```

Lets you subscribe to event types.

### HTTP Request

`{corpToken}/event/subscription/{subscriptionId}`

Parameter | Required | Description
------ | -------- | -----
type | yes | entity | fieldMapChange | jobMatchSearch.
names | yes | Required with "entity" type. A comma-separated list of entity names.
eventTypes | yes | Required with "entity" type. A comma-separated list of entity event types: INSERTED, UPDATED, DELETED.
BhRestToken | no | Token that represents a session established by the login process. Must be sent with all subsequent requests to the API. The session key can be provided in the BhRestToken query string, a cookie, or an HTTP header.

## <span class="tag">DELETE</span> /event/subscription

``` shell
curl https://rest{swimlane#}.bullhornstaffing.com/rest-services/e999/event/subscription/Abcde
&eventTypes=INSERTED,UPDATED,DELETED

# Example Response
{'result': True}

```

Lets you unsubscribe from event types.

### HTTP Request

`{corpToken}/event/subscription/{subscriptionId}`

Parameter | Required | Description
------ | -------- | -----
BhRestToken | no | Token that represents a session established by the login process. Must be sent with all subsequent requests to the API. The session key can be provided in the BhRestToken query string, a cookie, or an HTTP header.
