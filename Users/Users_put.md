[Return to Users](./Users)

# Update user with given pk

Change data of user with specified pk. You can pass all the fields or just the fields you want to change.

##### Endpoint: `/:pk`

#### Request:
This endpoint need login.
> If you're using postman or insomnia to check the API remember to put the token of the logged user on the `header`, as `Authorization: Bearer <token>`.
##### Request Body:
```json
{
    "name": "User",
    "surname": "Adult"
}
```
##### Response Body:
###### Response code: `200`
```json
{
    "msg": "User with id 1 was updated."
}
```

# Update password of user with given pk

Change password of user with specified pk

##### Endpoint: `/:pk/update-password`

#### Request:
This endpoint need login.
> If you're using postman or insomnia to check the API remember to put the token of the logged user on the `header`, as `Authorization: Bearer <token>`.
##### Request Body:
```json
{
    "oldPassword": "1234",
    "newPassword": "1324"
}
```
##### Response Body:
###### Response code: `200`
```json
{
    "id": 1,
    "name": "User",
    "age": 20,
    "surname": "Adult",
    "email": "adult@gmail.com",
    "nickname": "adult",
    "password": "$2b$10$QZF4md9wVbx6KS8wrLhze.uj.V82If/1.wyFkWfFhAnutkpkKyRHi",
    "isAdmin": true,
    "createdAt": "2022-02-26T20:12:57.000Z",
    "updatedAt": "2022-02-26T20:14:11.000Z"
}
```