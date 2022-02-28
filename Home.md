# Welcome to the movieClubBackend documentation!

To see the instalation of the api check the [README](https://github.com/luigiMinardi/movieClubBackend#movieclubbackend).

Here we will show how each endpoint works, its responses and behaviors and who can access each of them.

## Table of contents

**Gettin Started**
* [Home](./Home)
  * [Fields Dictionary](./Home#fields-acronyms-dictionary)
  * [Endpoints Dictionary](./Home#endpoints-acronyms-dictionary)

**Endpoints**
* [**Users**](./Users)
  * [POST](Users_post)
  * [GET](./Users_get)
  * [PUT](./Users_put)
  * [PUT](./Users_delete)

## Fields Acronyms dictionary

| field options |      term      |                                                             mean                                                              |
| :-----------: | :------------: | :---------------------------------------------------------------------------------------------------------------------------: |
|      unq      |     unique     |                                           the value of the field can't be repeated                                            |
|     !null     |  not nullable  |                                              the vaue of the field is obligatory                                              |
|      f++      | auto increment |                                      the value of the field is incremented automatically                                      |
|  dft\<val\>   | default value  |                       the value said in \<val\> is setted by default in the field if no value is passed                       |
|     auto      |   automatic    | the ORM manage this field and you don't need to pass a value to it. (if you pass some value you may cause a bug so take care) |
|      pk       |  primary key   |                                            is a unique key that identifies a table                                            |
|      fk       |  foreign key   |                      is a unique key from other table that identifies a relationship between two tables                       |
|    hashed     |   encrypted    |                                        the value of the field is encrypted by the api                                         |

## Endpoints Acronyms dictionary

|      option      |                                                           behavior                                                           |
| :--------------: | :--------------------------------------------------------------------------------------------------------------------------: |
|       auth       |                           check if the user token is valid, if so, allows user to access endpoint                            |
|       adm        |                              check if the user is admin, if so, allows user to access endpoint                               |
|       +18        |                                check if user is adult, if so, allows user to access endpoint                                 |
| :\<val\>\<type\> | endpoint with param, the param name and type may vary, the type isn't passed when using, it's just for explain the bahaviour |

# TODO

[] - Movies Endpoints

[] - Orders Endpoints

[] - Movie-DB Endpoints

## While the beautiful way of them is not made i'll mantain this table with the basic of their endpoints

### Movies Endpoints
The default endpoint is `<path>:<port>/movies`.
| method |                                         function                                          | path            |   check   |
| :----- | :---------------------------------------------------------------------------------------: | :-------------- | :-------: |
| POST   |                                    add new movie to db                                    | /               | auth, adm |
| GET    |                         return all movies that are not for adults                         | /               |           |
| GET    |                return all adult movies with specified title and popularity                | /favorites      |   auth    |
| GET    |                           return all movies that are for adults                           | /adult          | auth, +18 |
| GET    | return movie with specified pk, if user is underage and movie for adult, return forbidden | /:pk\<integer\> |   auth    |
| PUT    |                                     edit movie by pk                                      | /:pk\<integer\> | auth, adm |
| DELETE |                                    delete movie by pk                                     | /:pk\<integer\> | auth, adm |

### Orders Endpoints
The default endpoint is `<path>:<port>/orders`.
| method |             function              | path            |   check   |
| :----- | :-------------------------------: | :-------------- | :-------: |
| POST   |        add new order to db        | /               |   auth    |
| GET    |     return all orders from db     | /               | auth, adm |
| GET    | return all orders with rating > 6 | /top-rated      | auth, adm |
| GET    |  return order with specified pk   | /:pk\<integer\> |   auth    |
| DELETE |        delete order by pk         | /:pk\<integer\> |   auth    |

I didn't added PUT option since I don't think is something that need to be done.

### Orders Endpoints
The default endpoint is `<path>:<port>/movie-db`.
| method |                           function                           | path                       |  query param  |
| :----- | :----------------------------------------------------------: | :------------------------- | :-----------: |
| GET    |                 search movie in the movie-db                 | /search                    | ?q=\<search\> |
| GET    |          return upcomming movies from the movie-db           | /new                       |               |
| GET    |           return last movie added in the movie-db            | /latest                    |               |
| GET    |        return movies with best rating of the movie-db        | /top-rated                 |               |
| GET    | get movies that are similar to movie with pk in the movie-db | /similar-to/:pk\<integer\> |               |
| GET    |            return movie from the movie-db with pk            | /:pk\<integer\>            |               |
| GET    |       return reviews from the movie with specified pk        | /:pk\<integer\>/reviews    |               |