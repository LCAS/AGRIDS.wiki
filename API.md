## Fiware Orion API
AGRIDS uses Fireware Orion for data storage.

[AGRIDS Fiware API](https://app.swaggerhub.com/apis-docs/VISTA_LCAS/fiware-ngsi_v_2_specification/1.0#/)

[AGRIDS Fiware API JSON](https://github.com/LCAS/AGRIDS/blob/main/documents/agrids-fiwire-ngsiv2-openapi.json)

Note that by default the max number of entities returned by Orion is 20 to increase this use the query `limit=<number>` e.g. `limit=1000`, the max number is 1000.

## AGRIDS API
- To directly access data stored in Orion use an API key, admins can generate API keys from the `generate_key.html` page.
- To access data stored in Orion use `https://vista.zrok.lcas.group/v2_secure/entities?api_key=<API_KEY>`
- If you are running your own instance of AGRIDS use replece `vista.zrok.lcas.group` with `localhost` or the server name or IP address your instance is running on.
- To filter use the [Orion filtering options](https://fiware-orion.readthedocs.io/en/1.3.0/user/filtering/index.html), e.g. to return all vine rows where the vineyard ID is the Riseholme vineyard `http://vista.zrok.lcas.group/v2_secure/entities?type=VineRow&q=vineyard_id==riseholme&limit=1000&api_key=<API_KEY>`

### View Entities in Orion
TO view entities in Orion use a browser and URL `https://vista.zrok.lcas.group/v2_secure/entities?api_key=<API_KEY>`

Or the curl or request command.
```
curl -X GET "https://vista.zrok.lcas.group/v2_secure/entities?api_key=<API_KEY>" \
     -u "<user>:<password>"
```

To filter use the [Orion filtering options](https://fiware-orion.readthedocs.io/en/1.3.0/user/filtering/index.html), e.g. to return vine rows where the vineyard ID is the Riseholme vineyard use browser with URL `http://vista.zrok.lcas.group/v2_secure/entities?type=VineRow&q=vineyard_id==riseholmeapi_key=<API_KEY>`

Or the curl or request command.
```
curl -X GET "https://vista.zrok.lcas.group/v2_secure/entities?type=VineRow&q=vineyard_id==riseholme&api_key=<API_KEY>" \
     -u "<user>:<password>"
```

### Create Entities in Orion
Once you have an API key entities are created using the standard Orion POST method.

For example to create an entity with "entity_id" (a UUID), of type "Test" with an attribute "text" with value "hello", run this curl command.

```
curl -X POST "https://vista.zrok.lcas.group/v2_secure/entities?api_key=<API_KEY>" \
     -H "Content-Type: application/json" \
     -u "<user>:<password>" \
     -d '{
            "id": "<entity_id>",
            "type": "Test",
            "text": {
                "type": "Text",
                "value": "hello"
            }
        }'
```

### Update Entities in Orion
Entities are updated using the standard Orion PATCH method.

For example the entity with "entity_id" (a UUID) to update its attribute "text" with value "updated_hello", run this curl command.

```
curl -X PATCH "https://vista.zrok.lcas.group/v2_secure/entities/<entity_id>?api_key=<API_KEY>" \
     -H "Content-Type: application/json" \
     -u "<user>:<password>" \
     -d '{
            "text": {
                "value": "updated_hello"
            }
        }'
```


### Delete Entities in Orion
Entities are deleted using the standard Orion DELETE method.

For example to delete the entity with "entity_id" (a UUID) run this curl command.

```
curl -X DELETE "https://vista.zrok.lcas.group/v2_secure/entities/<entity_id>?api_key=<API_KEY>" \
     -u "<user>:<password>"
```

