The Raspberry Pi and React Frontend both communicate with a REST API defined in Spring. The protocol for REST route creation and documentation is detailed below.

[[_TOC_]]

# Postman

Rest routes are documented in [Postman](https://www.postman.com/). To get started, download the Postman desktop client and log in with username `g7t3`.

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

1. Check the API definition for an existing request that does what you want. If the request exists, then update the definition and/or the example request so that they are in agreement about the route structure, body, and response type.
![image](uploads/4189ae83a7b578d568ce76088adc7709/image.png)
2. If the request does not exist, the create a route **definition** in `APIs/PlantHealth/Definition` definition using [OpenApi 3.0 format](https://swagger.io/docs/specification/basic-structure/):

    a) If the route _path_ does not yet exist, then add the route path to the `paths:` attribute in `APIs/PlantHealth/Definition/index.yaml` and create a `.yaml` file in `APIs/PlantHealth/Definition/paths/.../myPath.yaml` for the corresponding path. See existing routes for the structure.

    b) Add the request (i.e. `get:`, `put:`, `post:`, or `delete:`) inside the `myPath.yaml` file including the expected body and response types. It might be useful to define new reusable schemas: see existing definitions for examples. Add error responses if relevant.

3. Add an example request in the correct folder of `APIs/PlantHealth/...` and test that it works as expected. If creating a new collection for which the user needs to be logged in, make sure that auth type `Bearer Token` is set with Token value `{{JWT}}` to send the JWT with each request.