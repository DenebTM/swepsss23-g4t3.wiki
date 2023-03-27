The Raspberry Pi and React Frontend both communicate with a REST API defined in Spring. The protocol for REST route creation and documentation is detailed below.

[[_TOC_]]

# Postman

REST routes are documented in [Postman](https://www.postman.com/).

:warning: :warning:  The [API Definition](https://www.postman.com/sweng-23/workspace/soft-eng-ss23/overview) should be the single source of truth for the routes and responses expected by the Raspberry Pi, Spring, and frontend to enable synchronisation across teams. Efforts should be made to communicate any changes and update the example routes accordingly. :warning: :warning: 

### Using The API Definition

1. Download the [Postman](https://www.postman.com/) desktop client and log in with username `g7t3`.
2. Navigate to APIs.
3. Click on `Definition` to preview the definition.
4. Search for any required routes including expected body and response types.
![image](uploads/4c54de7352536c38bbfd146d1f4f79eb/image.png)

### Postman Structure

The Postman API is structured as follows:
```
APIs/PlantHealth
├──Definition
│   ├───index.yaml           -- Definition root. Defines all request paths.
│   ├───schemas              -- Reusable object types (e.g. SensorStation, User, etc.)
│   ├───responses            -- Reusable response objects
│   ├───paths                -- Main source code 
│   └───parameters           -- Reusable request parameters
└──[runnable example requests]
```


### Testing a Request

1. Start the backend locally with `spring-boot:run`.
2. Make sure the Postman environment `Development` is set to set required environment variables.
3. Log in under `APIs/PlantHealth/Login` to save the JWT inside Postman. A 200 response should be returned and the JWT will be saved automatically and sent with future requests.
4. Open the desired request under `APIs/PlantHealth/` and set request parameters.
5. Click "Send".
![image](uploads/629aaaec0d0f97c1e3f8ccacccf28987/image.png)

### Adding a New API Request

1. Check the API definition for an existing request that does what you want (see [Using The API Definition](Using The API Definition)). If the request exists, then update the definition and/or the example request so that they are in agreement about the route structure, body, and response type.
![image](uploads/2eaf9657ac2b53f9eaa73f2fcaea89c8/image.png)

2. If the request does not exist, the create a route **definition** in `APIs/PlantHealth/Definition` using [OpenApi 3.0 YAML format](https://swagger.io/docs/specification/basic-structure/):

    a) If the route _path_ does not yet exist, then add the route path to the `paths:` attribute in `APIs/PlantHealth/Definition/index.yaml` and create a `.yaml` file in `APIs/PlantHealth/Definition/paths/.../myPath.yaml` for the corresponding path. See existing routes for the structure.

    b) Add the request (i.e. `get:`, `put:`, `post:`, or `delete:`) inside the `myPath.yaml` file including the expected body and response types. It might be useful to define new reusable schemas: see existing definitions for examples. Add error responses if relevant.

3. Add an example request in the correct folder of `APIs/PlantHealth/...` and test that it works as expected. If creating a new collection for which the user needs to be logged in, make sure that auth type `Bearer Token` is set with Token value `{{JWT}}` to send the JWT with each request.


# Related Issues

- Frontend <-> REST API: #31 
- Raspberry Pi <-> REST API: #60 