[Return to Movies](./Movies)

# Create new movie

Create a new movie on the database.

##### Endpoint: `/`

#### Request:
This endpoint need login.

<u>This endpoint is Admin Only.</u>

> If you're using postman or insomnia to check the API remember to put the token of the logged user on the `header`, as `Authorization: Bearer <token>`.
##### Request Body:
```json
{
    "title": "My Movie",
    "description": "This is a movie",
    "adult": true,
    "popularity": 7,
    "image": "http:/your.site/image-folder/any.jpg",
    "date": "2022-02-24 15:42:47"
}
```
##### Response Body:
###### Response code: `201`
```json
{
    "msg": "My Movie, created!"
}
```