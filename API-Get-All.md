# Intended use
* Get all building and location

# Request
* **URL**: {{API Endpoint}}/building
* **HTTP Method**: GET
* ## Body
* None

## Example
None
# Response success


  

     
     [{
        "id": 1,  
        "buildingName": "C",
        "locations": [
            {
                "id": 2,
                "locationName": "Level 1 Lobby1",
                "locationNumber": "A-01-Lobby",
                "area": "120.110 m2",
                "children": [
                    {
                        "id": 3,
                        "locationName": "Level 1 Lobby2",
                        "locationNumber": "A-01-Lobby2",
                        "area": "120.110 m2",
                        "children": []
                    }
                ]
            }
        ]
    },
    {
        "id": 4,
        "buildingName": "123",
        "locations": []
    }]

* ## Body


# Response error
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