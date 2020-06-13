##Welcome to the tenpo-calculator-challenge wiki!


##### Signup user

----
POST /auth/signup
{   "username": "fermin",
    "password": "password",
    "confirmPassword": "password"
}
----

##### Login user

----
POST /auth/login
{   "username": "fermin",
    "password": "password"
}
----

##### Perform add operation

----
GET /add/?first_operator=4&second_operator=5

Request header -> "Authorization": {JWTToken}
----

##### Logout user

----
GET /auth/logout

Request header -> "Authorization": {JWTToken}
----