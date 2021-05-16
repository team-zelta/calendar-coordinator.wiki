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

## Delete

# Group
## Create

## Join

## Get by id

## Get all

## Delete

# Calendar
## Create

## Get by id

## Get all

## Delete

# Event
## Create

## Get by id

## Get all

## Delete
