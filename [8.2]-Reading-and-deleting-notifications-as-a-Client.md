## Checking the capabilities of the server

In order to find out if notifications is installed/enabled on the server you can run a request against the capabilities endpoint: `/ocs/v1.php/cloud/capabilities`

```json
{
  "ocs": {
    ...
    "data": {
      ...
      "capabilities": {
        ...
        "notifications": {
          "endpoints": [
            "get",
            "delete"
          ]
        }
      }
    }
  }
}
```


## Getting the notifications of a user

The user needs to be identified/logged in by the server. Then you can just run a simple GET request against `/index.php/apps/notifications` to grab a list of notifications:

```json
[
  {
    "notification_id": 61,
    "app": "files_sharing",
    "user": "admin",
    "timestamp": 1441187968,
    "object_type": "remote_share",
    "object_id": 13,
    "subject": "You received admin@localhost\/ownCloud\/master\/core as a remote share from test",
    "message": "",
    "link": "",
    "icon": "",
    "actions": [
      {
        "label": "Accept",
        "icon": "",
        "link": "http:\/\/localhost\/ownCloud\/master\/core\/ocs\/v1.php\/apps\/files_sharing\/api\/v1\/remote_shares\/13",
        "type": "POST"
      },
      {
        "label": "Decline",
        "icon": "",
        "link": "http:\/\/localhost\/ownCloud\/master\/core\/ocs\/v1.php\/apps\/files_sharing\/api\/v1\/remote_shares\/13",
        "type": "DELETE"
      }
    ]
  }
]
```

**Note:** In case the Request return status code 204 (No content), you can slow down the polling to once per hour. This status code means that there is no app, that can generate notifications.

### Specification

Optional elements are still set in the array, the value is just empty:

Type | Empty value
---- | -----------
string | `""`
array | `[]`

#### Notification Element

Field name | Type | Value description
---------- | ---- | -----------------
notification_id | int | Unique identifier of the notification, can be used to dismiss a notification
app | string | Name of the app that triggered the notification
user | string | User id of the user that receives the notification
timestamp | int | UNIX timestamp when the notification was triggered
object_type | string | Type of the object the notification is about, that can be used in php to mark a notification as resolved
object_id | int | Type of the object the notification is about, that can be used in php to mark a notification as resolved
subject | string | Translated short subject that should be presented to the user
message | string | (Optional) Translated potentially longer message that should be presented to the user
link | string | (Optional) A link that should be followed when the subject/message is clicked
icon | string | (Optional) An icon that should be displayed close to the subject. The value itself still has to be discussed
actions | array | (Optional) An array of action elements


#### Action Element

Field name | Type | Value description
---------- | ---- | -----------------
label | string | Translated short label of the action/button that should be presented to the user
link | string | A link that should be followed when the action is performed/clicked
type | string | HTTP method that should be used for the request against the link: GET, POST, DELETE
icon | string | (Optional) An icon that should be displayed close to the label. The value itself still has to be discussed


## Deleting a notification for a user

In order to delete a notification, you can send a DELETE request against `/index.php/apps/notifications/{id}`
