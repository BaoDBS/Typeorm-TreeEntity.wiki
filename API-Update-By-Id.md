# Intended use
* Update by id

# Request
* **URL**: {{API Endpoint}}/building/:id
* **HTTP Method**: PUT
* ## Body
> ` { "locationName": "Level 2",    "locationNumber": "A-02" }`
## Example
* URL
> `
> {{API Endpoint}}/building/2
> `
* Body
> ` { "locationName": "Level 2",    "locationNumber": "A-02" }`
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

* ### Body invalid



>      {
>       "message": [
>         "locationName must be a string",
>         "locationName should not be empty",
>         "locationNumber must be a string",
>         "locationNumber should not be empty"
>     ],
>     "error": "Bad Request",
>     "statusCode": 400 
>      }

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