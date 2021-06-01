# Account
## Create
```
POST /api/v1/accounts

{
    "username": "Tony",
    "email": "tony@gmail.com",
    "password": "tony_password"
}
```

output: 
```
{
    "message": "Account saved",
    "account_id": "e2d51050-5c1b-4b27-ae4c-df2b4fde8dc5"
}
```

## Get by id
```
GET /api/v1/accounts/{account_id}
```

output:
```
{
    "id": "e2d51050-5c1b-4b27-ae4c-df2b4fde8dc5",
    "username": "Tony",
    "email": "tony@gmail.com"
}
```

## Get all
```
GET /api/v1/accounts
```

output:
```
[
    {
        "id": "e2d51050-5c1b-4b27-ae4c-df2b4fde8dc5",
        "username": "Tony",
        "email": "tony@gmail.com"
    },
    {
        "id": "f94dc1da-22a3-475a-86e0-7c7aaf2aaa21",
        "username": "Joe",
        "email": "joe@gmail.com"
    }
]
```

## Delete by id
```
GET /api/v1/accounts/{account_id}/delete 
```

output:
```
{
    "id": "f94dc1da-22a3-475a-86e0-7c7aaf2aaa21",
    "username": "Joe",
    "email": "joe@gmail.com"
}
```

# Authenticate
## User
```
POST /api/v1/auth/authenticate

{
    "username": "Tony",
    "password": "tony_password"
}
```

output:
```
{
    "id": "e2d51050-5c1b-4b27-ae4c-df2b4fde8dc5",
    "username": "Tony",
    "email": "tony@gmail.com"
}
```

# Group
## Create
```
POST /api/v1/accounts/{account_id}/groups
{
    "groupname": "group1",
    "password": "group1_password"
}
```

output:
```
{
    "message": "Group saved",
    "group_id": "ae6be9b6-59c9-46a7-8e99-4ef086afd006"
}
```

## Join
```
POST /api/v1/accounts/{account_id}/groups/join

{
    "group_id": "ae6be9b6-59c9-46a7-8e99-4ef086afd006",
    "password": "group1_password"
}
```

output:
```
{
    "message": "Group joined",
    "group_id": "ae6be9b6-59c9-46a7-8e99-4ef086afd006"
}
```

## Get by id
```
GET /api/v1/groups/{group_id}
```

output: 
```
{
    "id": "ae6be9b6-59c9-46a7-8e99-4ef086afd006",
    "groupname": "group1"
}
```

## Get all
```
GET /api/v1/groups
```

output:
```
[
    {
        "id": "bc2452b2-7e37-43a5-8620-d64fbda7a468",
        "groupname": "group"
    },
    {
        "id": "ae6be9b6-59c9-46a7-8e99-4ef086afd006",
        "groupname": "group1"
    },
    {
        "id": "44e97d9d-3418-4b2c-8b9c-458481ce2e47",
        "groupname": "group2"
    }
]
```

## Delete
```
GET /api/v1/groups/{group_id}/delete
```

output:
```
{
    "id": "ae6be9b6-59c9-46a7-8e99-4ef086afd006",
    "groupname": "group1"
}
```

## Add calendar to group
```
POST api/v1/groups/add-calendar

{
    "group_id": "a2f636c8-4e5a-4714-90e3-83eab7dec417",
    "calendar_id": "8bee517e-a7d4-4120-985e-4dc9acce513e"
}
```

output:
```
{
    "message": "Add calendar to group success",
    "calendar_id": "8bee517e-a7d4-4120-985e-4dc9acce513e"
}
```

## Get group owned calendars
```
GET /api/v1/groups/{group_id}/calendars
```

output:
```
[
    {
        "id": "8bee517e-a7d4-4120-985e-4dc9acce513e",
        "summary": "sample calendar",
        "description": "sample description",
        "location": "NTHU",
        "time_zone": "Asia/Taipei",
        "access_role": ""
    }
]
```

## Get group common busy time
```
Get GET /api/v1/groups/{group_id}/common-busy-time/{calendar_mode}/{year}-{month}-{day}
```
* calendar_mode: week, day

output:
```
[
    {
        "id": null,
        "gid": null,
        "status": null,
        "summary": null,
        "description": null,
        "location": null,
        "start_date": null,
        "start_date_time": "2021-04-19 09:00:00 +0800",
        "start_time_zone": null,
        "end_date": null,
        "end_date_time": "2021-04-19 18:00:00 +0800",
        "end_time_zone": null
    }
]
```

## Get group all events
```
Get GET /api/v1/groups/{group_id}/events/{calendar_mode}/{year}-{month}-{day}
```
* calendar_mode: week, day

output:
```
[
    {
        "calendar_id": "01f8ad42-1710-4e8e-8cd4-64d13276278c",
        "events": [
            {
                "id": "5d9f9479-7b77-423d-b5a1-42b19aaab935",
                "calendar_id": "01f8ad42-1710-4e8e-8cd4-64d13276278c",
                "gid": "abc001",
                "status": "confirmed",
                "summary": "Project Meeting",
                "description": "Discuss the progress of the project.",
                "location": "NTHU",
                "start_date": null,
                "start_date_time": "2021-06-01 01:00:00 +0800",
                "start_time_zone": "Asia/Taipei",
                "end_date": null,
                "end_date_time": "2021-06-01 03:00:00 +0800",
                "end_time_zone": "Asia/Taipei"
            }
        ]
    },
    {
        "calendar_id": "24d6ac72-75ca-4a2a-ae87-731d71419d1d",
        "events": [
            {
                "id": "06be3d9c-a700-43b2-9997-7888de67a3af",
                "calendar_id": "24d6ac72-75ca-4a2a-ae87-731d71419d1d",
                "gid": "abc001",
                "status": "confirmed",
                "summary": "Project Meeting",
                "description": "Discuss the progress of the project.",
                "location": "NTHU",
                "start_date": null,
                "start_date_time": "2021-05-31 22:00:00 +0800",
                "start_time_zone": "Asia/Taipei",
                "end_date": null,
                "end_date_time": "2021-06-01 01:00:00 +0800",
                "end_time_zone": "Asia/Taipei"
            }
        ]
    }
]
```

# Calendar
## Create
```
POST /api/v1/accounts/{account_id}/calendars

{
    "summary": "sample calendar",
    "description": "sample description",
    "location": "NTHU",
    "time_zone": "Asia/Taipei",
    "access_role": "owner"
}
```

output:
```
{
    "message": "Calendar saved",
    "calendar_id": "e99b4cdb-5216-4888-a43e-b6f02f0f9f14"
}
```

## Get by id
```
GET /api/v1/calendars/{calendar_id}
```

output: 
```
{
    "id": "e99b4cdb-5216-4888-a43e-b6f02f0f9f14",
    "summary": "sample calendar",
    "description": "sample description",
    "location": "NTHU",
    "time_zone": "Asia/Taipei",
    "access_role": "owner"
}
```

## Get all
```
GET /api/v1/calendars
```

output: 
```
[
    {
        "id": "e99b4cdb-5216-4888-a43e-b6f02f0f9f14",
        "summary": "sample calendar",
        "description": "sample description",
        "location": "NTHU",
        "time_zone": "Asia/Taipei",
        "access_role": ""
    },
    {
        "id": "8212856e-992f-4040-82f5-fb3aab142228",
        "summary": "sample calendar",
        "description": "sample description",
        "location": "NTHU",
        "time_zone": "Asia/Taipei",
        "access_role": ""
    }
]
```

## Delete
```
GET /api/v1/calendars/{calendar_id}/delete
```

output:
```
{
    "id": "8212856e-992f-4040-82f5-fb3aab142228",
    "summary": "sample calendar",
    "description": "sample description",
    "location": "NTHU",
    "time_zone": "Asia/Taipei",
    "access_role": ""
}
```

# Event
## Create
```
POST /api/v1/calendars/{calendar_id}/events 

{
    "gid": "abc001",
    "status": "confirmed",
    "summary": "Project Meeting",
    "description": "Discuss the progress of the project.",
    "location": "NTHU",
    "start_date": "",
    "start_date_time": "2021-04-19T09:00:00+08:00",
    "start_time_zone": "Asia/Taipei",
    "end_date": "",
    "end_date_time": "2021-04-19T12:00:00+08:00",
    "end_time_zone": "Asia/Taipei"
}
```

output:
```
{
    "message": "Event saved",
    "event_id": "1bda92e8-42c2-453b-8322-deef258ea3f5"
}
```

## Get by id
```
GET /api/v1/calendars/{calendar_id}/events/{event_id}
```

output:
```
{
    "id": "1bda92e8-42c2-453b-8322-deef258ea3f5",
    "gid": "abc001",
    "status": "confirmed",
    "summary": "Project Meeting",
    "description": "Discuss the progress of the project.",
    "location": "NTHU",
    "start_date": null,
    "start_date_time": "2021-04-19 09:00:00 +0800",
    "start_time_zone": "Asia/Taipei",
    "end_date": null,
    "end_date_time": "2021-04-19 12:00:00 +0800",
    "end_time_zone": "Asia/Taipei"
}
```

## Get all
```
GET /api/v1/calendars/{calendar_id}/events
```

output:
```
[
    {
        "id": "08646ffe-5402-4ee2-bce6-c8d671a9a8d1",
        "gid": "abc001",
        "status": "confirmed",
        "summary": "Project Meeting",
        "description": "Discuss the progress of the project.",
        "location": "NTHU",
        "start_date": null,
        "start_date_time": "2021-04-19 09:00:00 +0800",
        "start_time_zone": "Asia/Taipei",
        "end_date": null,
        "end_date_time": "2021-04-19 12:00:00 +0800",
        "end_time_zone": "Asia/Taipei"
    },
    {
        "id": "5e7fdcdb-1a2f-434b-ba83-16370e59a05f",
        "gid": "abc001",
        "status": "confirmed",
        "summary": "Project Meeting",
        "description": "Discuss the progress of the project.",
        "location": "NTHU",
        "start_date": null,
        "start_date_time": "2021-04-19 09:00:00 +0800",
        "start_time_zone": "Asia/Taipei",
        "end_date": null,
        "end_date_time": "2021-04-19 12:00:00 +0800",
        "end_time_zone": "Asia/Taipei"
    }
]
```

## Delete
```
GET /api/v1/calendars/{calendar_id}/events/{event_id}/delete
```

output:
```
{
    "id": "5e7fdcdb-1a2f-434b-ba83-16370e59a05f",
    "gid": "abc001",
    "status": "confirmed",
    "summary": "Project Meeting",
    "description": "Discuss the progress of the project.",
    "location": "NTHU",
    "start_date": null,
    "start_date_time": "2021-04-19 09:00:00 +0800",
    "start_time_zone": "Asia/Taipei",
    "end_date": null,
    "end_date_time": "2021-04-19 12:00:00 +0800",
    "end_time_zone": "Asia/Taipei"
}
```
