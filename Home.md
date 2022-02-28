# Welcome to the movieClubBackend documentation!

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
