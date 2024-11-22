# Intended use
* Delete by id

# Request
* **URL**: {{API Endpoint}}/building/:id
* **HTTP Method**: DELETE
* ## Body
* None

## Example
> `
> {{API Endpoint}}/building/1
> `
# Response success

* ## Body
> `
> {
>     "result": true
> }
> `
# Response error
##  HTTP Status Code 400
* ### id is not a number
`{`
    `"message": "Validation failed (numeric string is expected)",`
    `"error": "Bad Request",`
    `"statusCode": 400`
`}`
* ### id does not exist
> `
> {
>     "message": {
>         "code": "ID_DOES_NOT_EXIST",
>         "message": "id does not exist"
>     }
> }
> `
## HTTP Status Code 500
* ### INTERNAL_SERVER_ERROR
> `
> {
>     "message": {
>         "code": "INTERNAL_SERVER_ERROR",
>         "message": "INTERNAL_SERVER_ERROR"
>     }
> }
> `