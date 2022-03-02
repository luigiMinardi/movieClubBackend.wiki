[Return to Movies](./Movies)

# Delete movie with given pk

Delete movie with specified pk from the database.

##### Endpoint: `/:pk`

#### Request:
This endpoint need login.

<u>This endpoint is Admin Only.</u>

> If you're using postman or insomnia to check the API remember to put the token of the logged user on the `header`, as `Authorization: Bearer <token>`.

##### Response Body:
###### Response code: `201`
```json
{
	"msg": "Movie with id 3 was deleted."
}
```