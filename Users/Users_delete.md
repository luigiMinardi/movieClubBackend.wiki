[Return to Users](./Users)

# Delete user with given pk

Delete user with specified pk from database.

##### Endpoint: `/:pk`

##### Request:
This endpoint need login.

<u>This endpoint is Admin Only.</u>

After beign logged in as an administrator, go to the [endpoint](#endpoint-pk) and you'll get the response. 

> If you're using postman or insomnia to check the API remember to put the token of the logged user on the `header`, as `Authorization: Bearer <token>`.
##### Response Body:
###### Response code: `200`
```json
{
	"msg": "User with id 2 was deleted."
}
```