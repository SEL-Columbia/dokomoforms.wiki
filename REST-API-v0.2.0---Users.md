# Users

1. [List Users](#list-users)
2. [Get a Single User](#single-user)
3. [Create a New User](#create-user)
4. [Update a User](#update-user)
5. [Delete a User](#delete-user)
6. [Notes on User Roles](#user-roles)


Users in the Dokomo application can exist as one of two roles, **administrator** or **enumerator**. 

Admins have full access to create, read, updated, and delete data in the system through both the administration area of the application and the API. 

Enumerators are assigned to surveys by an administrator, and can only submit data to surveys to which they've been assigned. They have no other permissions in the system.

### <a name="list-users"></a> List Users
*Requires Authentication*
```
GET /api/v0/users
```
#### Query Parameters
| Name | Type | Default | Description |
| ---- | ---- | ------- | ----------- |
| offset | integer | 0 | The offset of the result set. |
| limit | integer |  | Limits the number of results in the result set. |
| role | string |  | Filters on the `role` property of the User. |
| fields | string | all fields | A comma-delimited list of user properties that should be returned. |
| search | string OR regex |  | A string or regex to search on. |
| regex | boolean | false | Whether or not to parse the search param as a regex. |
| search_fields | string | title | A comma-delimited list of user properties that should be searched. |
| order_by | string | created_on:DESC | A comma-delimited list of user properties with order direction, e.g. title:ASC,created_on:DESC |
| draw | integer |  | If included in the request, the `draw` parameter will be returned in the response unaltered. |

*Note: All parameters are optional.*

If there is an error, the response will contain a single `error` property containing the error message.

The response will consist of an object with a `users` property that contains the array of User objects, as well as a handful of meta data properties:

`limit`: If a limit query arguments was supplied in the request, it is reflected in the response

`offset`: If a offset query arguments was supplied in the request, it is reflected in the response

`total_entries`: The total number of results *before* filtering

`filtered_entries`: The number of results *after* filtering

`draw`: If a draw query arguments was supplied in the request, it is reflected in the response


#### Example Response:
```json
{
    "limit": 2,
    "offset": 5,
    "users": [
        {
            "id": "8e6e6905-3d18-4230-87ce-435fd074d421",
            "deleted": false,
            "name": "Test McPhearson",
            "emails": [
                "test@dokomodata.org"
            ],
            "preferences": {
                "default_language": "English"
            },
            "role": "administrator",
            "surveys": [],
            "allowed_surveys": [
            ],
            "admin_surveys": [
                "1e6e6905-3d18-4230-87ce-435fd074d421",
                "2e6e6905-3d18-4230-87ce-435fd074d421",
                "3e6e6905-3d18-4230-87ce-435fd074d421"
            ],
            "last_update_time": "2015-07-01T18:17:18.984452+00:00"
        },
        {
            "id": "7e6e6905-3d18-4230-87ce-435fd074d412",
            "deleted": false,
            "name": "Mac Testerson",
            "emails": [
                "mact@dokomodata.org"
            ],
            "preferences": {
                "default_language": "English"
            },
            "role": "enumerator",
            "allowed_surveys": [],
            "last_update_time": "2015-07-01T18:17:18.984452+00:00"
        }
    ]
}
```

### <a name="single-user"></a> Get a Single User
*Requires Authentication*
```
/api/v0/users/<User_UUID>
```

#### Example Response:
```json
{
    "id": "8e6e6905-3d18-4230-87ce-435fd074d421",
    "deleted": false,
    "name": "Test McPhearson",
    "emails": [
        "test@dokomodata.org"
    ],
    "preferences": {
        "default_language": "English"
    },
    "role": "administrator",
    "surveys": [],
    "allowed_surveys": [],
    "admin_surveys": [
        "1e6e6905-3d18-4230-87ce-435fd074d421",
        "2e6e6905-3d18-4230-87ce-435fd074d421",
        "3e6e6905-3d18-4230-87ce-435fd074d421"
    ],
    "last_update_time": "2015-07-01T18:17:18.984452+00:00"
}
```

### <a name="create-user"></a> Create a New User
*Requires Authentication*
```
POST /api/v0/users
```

#### Example Request Body:
```json
{
    "name": "Test McPhearson",
    "emails": [
        "test@dokomodata.org"
    ],
    "preferences": {
        "default_language": "English"
    },
    "role": "administrator",
    "surveys": [],
    "allowed_surveys": [],
    "admin_surveys": [
        "1e6e6905-3d18-4230-87ce-435fd074d421",
        "2e6e6905-3d18-4230-87ce-435fd074d421",
        "3e6e6905-3d18-4230-87ce-435fd074d421"
    ]
}
```

#### Example Response:
```json
{
    "id": "8e6e6905-3d18-4230-87ce-435fd074d421",
    "deleted": false,
    "name": "Test McPhearson",
    "emails": [
        "test@dokomodata.org"
    ],
    "preferences": {
        "default_language": "English"
    },
    "role": "administrator",
    "surveys": [],
    "allowed_surveys": [],
    "admin_surveys": [
        "1e6e6905-3d18-4230-87ce-435fd074d421",
        "2e6e6905-3d18-4230-87ce-435fd074d421",
        "3e6e6905-3d18-4230-87ce-435fd074d421"
    ],
    "last_update_time": "2015-07-01T18:17:18.984452+00:00"
}
```

### <a name="update-user"></a> Update a User
*Requires Authentication*
```
PUT /api/v0/users/<User_UUID>
```

#### Example Request Body:
```json
{
    "preferences": {
        "default_language": "Español"
    }
}
```

#### Example Response:
```json
{
    "id": "8e6e6905-3d18-4230-87ce-435fd074d421",
    "deleted": false,
    "name": "Test McPhearson",
    "emails": [
        "test@dokomodata.org"
    ],
    "preferences": {
        "default_language": "Español"
    },
    "role": "administrator",
    "surveys": [],
    "allowed_surveys": [],
    "admin_surveys": [
        "1e6e6905-3d18-4230-87ce-435fd074d421",
        "2e6e6905-3d18-4230-87ce-435fd074d421",
        "3e6e6905-3d18-4230-87ce-435fd074d421"
    ],
    "last_update_time": "2015-07-01T18:17:18.984452+00:00"
}
```

### <a name="delete-user"></a> Delete User
*Requires Authentication*
```
DELETE /api/v0/users/<User_UUID>
```

Delete requests have no response payload. A successful deletion will respond with an empty `204` No Content status code.

**Note**: Deletions are non-destructive; data is simply marked as deleted, and will no longer appear in standard queries.


### <a name="user-roles"></a> Notes on User Roles

There are effectively two roles for users, **administrator** and **enumerator**. Administrators have full admin rights; they can create, read, update, and delete any data in the system, including surveys, submissions, and other users of the system. Enumerators are users who have been created specifically as survey submitters. They are assigned specific surveys to which they can submit, and do not have any other access to the system.

As such, a Survey can be designated either as a **public** survey or an **enumerator_only** survey. In order to associate enumerators with a Survey, it must be created as **enumerator_only**.

In the User API, these different roles affect the fields that are returned. 


Users with the `enumerator` role will have a single survey-related field:

`allowed_surveys` - an array of UUIDs corresponding to the Surveys to which the user has been assigned.


Users with the `administrator` role will have three survey-related fields:

`surveys` - an array of UUIDs corresponding to the Surveys this admin has _created_

`admin_surveys` - an array of UUIDs corresponding to Surveys which this admin is _responsible for administering_

`allowed_surveys` - as with enumerators, administrators can be assigned to enumerator_only Surveys