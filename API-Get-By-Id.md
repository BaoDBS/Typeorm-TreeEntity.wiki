# Intended use
Get building and location information

# Request
* **URL**: {{API Endpoint}}/building/:id
* **HTTP Method**: GET
## Body
* The case when creating a building (root node)
`{
    "buildingName": "A"
}`
* The case of creating a location as a descendant of a building (root node)
`
{
   "locationName": "Level 1",
   "locationNumber": "A-01",
   "area": "120.110 m2",
   "parentNameBuilding": "A"
}
`
* The case when creating a position that is a descendant of another position
`
{
    "locationName": "Level 1 Lobby",
    "locationNumber": "A-01-Lobby",
    "area": "200.111 m2",
    "parentNumberLocation": "A-01"
}
`
## Example
`
{
   "locationName": "Level 1",
   "locationNumber": "A-01",
   "area": "120.110 m2",
   "parentNameBuilding": "A"
}
`
# Response success

## Body
`
{
    "result": true
}
`
# Response error