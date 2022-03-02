[Return to Movies](./Movies)

# Update movie with given pk

Change data of movie with specified pk. You can pass all the fields or just the fields you want to change.

##### Endpoint: `/:pk`

#### Request:
This endpoint need login.

<u>This endpoint is Admin Only.</u>

> If you're using postman or insomnia to check the API remember to put the token of the logged user on the `header`, as `Authorization: Bearer <token>`.
##### Request Body:
```json
{
    "title": "My Movie With New Name",
    "description": "The other description was bad so this is a new one",
    "popularity": 6.5
}
```
##### Response Body:
###### Response code: `200`
```json
{
	"msg": "Movie with id 2 was updated."
}
```