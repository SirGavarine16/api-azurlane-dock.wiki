## Reach Endpoint

To reach this endpoint you must send a GET request to api/shipgirls/:name where the :name will be the shipgirl to query.

## Response

This endpoint returns a data object with the following properties:
```
id: string,
names: object,
hullType: string,
class: string,
skills: array,
misc: object,
skins: array,
nationality: string,
thumbnail: string,
obtainedFrom: object,
construction: object,
```