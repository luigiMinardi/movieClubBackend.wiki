# Welcome to the movieClubBackend documentation!
**CONGRATULATIONS!**
> **You discovered a not so secret endpoint of our API and/or a not so secret page of our documentation.**
>
>This page is set to be the default redirect when you access the root endpoint of the API. That means that if you go to `/` you get here!.
>
>The endpoint is: `<path>:<port>/`
>
>Example: `localhost:3000` or `localhost:3000/`
>
>If you have come from the deployed api the endpoint was: `https://lug-movie-club.herokuapp.com` or `https://lug-movie-club.herokuapp.com/`

> You also can get here if you put some endpoint wrongly, like (`/user` instead of `/users`).
---

To see the instalation of the api check the [README](https://github.com/luigiMinardi/movieClubBackend#movieclubbackend). 

To use the deployed API, the base endpoint is `https://lug-movie-club.herokuapp.com`. When you see `<path>:<port>` on the documentation just think of it at the base endpoint.

To know how each endpoint works, its responses and behaviors and who can access each of them check this documentation, you can navigate through the Sidebar or with this table of contents below.

I personally recommend you to take a look at the `Gettin Started` before start using the endpoints.

## Table of contents

🏁 **Gettin Started**

[![Installing](https://img.shields.io/badge/-Installation-brightgreen)](https://github.com/luigiMinardi/movieClubBackend#installing)
* [Home](./Home)
  * [Fields Dictionary](./Home#fields-acronyms-dictionary)
  * [Endpoints Dictionary](./Home#endpoints-acronyms-dictionary)
---
🚩 **Endpoints**
* [**Users**](./Users) 👥
  <details><summary><a href="./Users_post">POST</a></summary>

    * [Create New User](./Users_post#creating-one-normal-user)
    * [Create Admin User](./Users_post#creating-one-admin)
    * [Find user by Email](./Users_post#finding-user-by-email)
    * [Login user](./Users_post#login-a-user)
  </details>

  <details><summary><a href="./Users_get">GET</a></summary>

    * [Return all users](./Users_get#get-all-users)
    * [Return user by pk](./Users_get#get-user-with-given-pk)
  </details>

  <details><summary><a href="./Users_put">PUT</a></summary>
  
    * [Update user by pk](./Users_put#update-user-with-given-pk)
    * [Update user password by pk](./Users_put#update-password-of-user-with-given-pk)
  </details>

  <details><summary><a href="./Users_delete">DELETE</a></summary>

    * [Remove user by pk](./Users_delete#delete-user-with-given-pk)
  </details>

* [**Movies**](./Movies) 🎬️
  <details><summary><a href="./Movies_post">POST</a></summary>

    * [Create new movie](./Movies_post#create-new-movie)
  </details>

  <details><summary><a href="./Movies_get">GET</a></summary>

    * [Return all movies](./Movies_get#get-all-movies)
    * [Return all adult movies](./Movies_get#get-all-adult-movies)
    * [Return movie by pk](./Movies_get#get-one-movie)
    * [Return popular adult movies with given title](./Movies_get#get-all-adult-movies-with-title-and-popularity)
  </details>

  <details><summary><a href="./Movies_put">PUT</a></summary>

    * [Update movie by pk](./Movies_put#update-movie-with-given-pk)
  </details>

  <details><summary><a href="./Movies_delete">DELETE</a></summary>

    * [Remove movie by pk](./Movies_delete#delete-movie-with-given-pk)
  </details>

* [**Orders**](./Orders) 🧾
  <details><summary><a href="./Orders_post">POST</a></summary>

    * [Create new order](./Orders_post#create-new-order)
  </details>

  <details><summary><a href="./Orders_get">GET</a></summary>

    * [Return all orders](./Orders_get#get-all-orders)
    * [Return order by pk](./Orders_get#get-order-with-given-pk)
    * [Return popular orders](./Orders_get#get-orders-with-rating--6)
  </details>

  <details><summary><a href="./Orders_delete">DELETE</a></summary>

    * [Remove order by pk](./Orders_delete#delete-order-with-given-pk)
  </details>
---
