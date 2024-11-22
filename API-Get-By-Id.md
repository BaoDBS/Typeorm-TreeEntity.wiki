# Intended use
* Get by id

# Request
* **URL**: {{API Endpoint}}/building/:id
* **HTTP Method**: GET
* ## Body
* None

## Example
> `
> {{API Endpoint}}/building/1
> `
# Response success

* ## Body
>  `
> {
>     "id": 3,
>     "locationName": "Level 1 Lobby2",
>     "locationNumber": "A-01-Lobby2",
>     "area": "120.110 m2"
> }
>  `
# Response error
##  HTTP Status Code 400
* ### id does not exist
> `
> {
>     "message": {
>         "code": "ID_DOES_NOT_EXIST",
>         "message": "id does not exist"
>     }
> }
> `
## HTTP Status Code500
* ### INTERNAL_SERVER_ERROR
> `
> {
>     "message": {
>         "code": "INTERNAL_SERVER_ERROR",
>         "message": "INTERNAL_SERVER_ERROR"
>     }
> }
> `