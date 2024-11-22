# Intended use
* Create building or location information

# Request
* **URL**: {{API Endpoint}}/building
* **HTTP Method**: POST
* ## Body
* Case 1: The case when creating a building (root node)
 > `{
 >     "buildingName": "A"
 > }`
* Case 2:The case of creating a location as a descendant of a building (root node)
> `
> {
>    "locationName": "Level 1",
>    "locationNumber": "A-01",
>    "area": "120.110 m2",
>    "parentNameBuilding": "A"
> }
> `
* Case 3:The case when creating a position that is a descendant of another position
> `
> {
>     "locationName": "Level 1 Lobby",
>     "locationNumber": "A-01-Lobby",
>     "area": "200.111 m2",
>     "parentNumberLocation": "A-01"
> }
> `
## Example
> `
> {
>    "locationName": "Level 1",
>    "locationNumber": "A-01",
>    "area": "120.110 m2",
>    "parentNameBuilding": "A"
> }
> `
# Response success

* ## Body
`
{
    "result": true
}
`
# Response error
## HTTP Status Code 400
* ### buildingName exist
> `
> {
>     "message": {
>         "code": "BUILDING_NAME_EXIST",
>         "message": "buildingName exist"
>     }
> }
> `
* ### locationName, locationNumber, area should not be empty
> `
> {
>     "message": {
>         "code": "BAD_REQUEST",
>         "message": "locationName, locationNumber, area should not be empty"
>     }
> }
> `
* ### parentNameBuilding, parentNumberLocation should not be empty
`
> {
>     "message": {
>         "code": "BAD_REQUEST",
>         "message": "parentNameBuilding, parentNumberLocation should not be empty"
>     }
> }
> `
* ### buildingName does not exist when creating in case 2
> `
> {
>     "message": {
>         "code": "BUILDING_NAME_DOES_NOT_EXIST",
>         "message": "buildingName does not exist"
>     }
> }
> `
* ### locationNumber does not exist when creating in case 3
> `
> {
>     "message": {
>         "code": "LOCATION_NUMBER_DOES_NOT_EXIST",
>         "message": "locationNumber does not exist"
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