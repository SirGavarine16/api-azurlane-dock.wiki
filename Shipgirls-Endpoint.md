## Reach Endpoint

To reach this endpoint you must send a GET request to api/shipgirls.

## Response

This endpoint returns a data object with the following properties:
```
message: string,
shipgirls: array,
total: number,
```

## Query Params

You can also filter the shipgirls using the following query params:

- __n__ to filter using the nationality prop.
- __r__ to filter using the rarity prop.
- __h__ to filter using the hullType prop.
- __s__ to filter using the name prop.