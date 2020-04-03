# General
The API was built following standard REST methods. Depending on the required task, please use the appropriate REST method (GET, POST, DELETE, etc) as there may be unintended consequences if you initiate a request using the wrong method. The structure of the data models returned or required for each request are outlined in the [Data Models wiki](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models). If any error is encountered when using the API, refer to the [Errors wiki](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Errors) to figure out what the problem may be. If the error is not outlined there, you may go ahead and contact me, Tendaishe, to work through whatever issue it is. All endpoints, except for the ones triggered by Particle web-hooks, require authentication. Make sure the Firebase token is included in the body of all requests.

**_Note: Since we are still in the development stage, these endpoints can be accessed without the authentication tokens for now._**
 
# Planes endpoints
These are the endpoints to access all plane related data from the server. 

## Retrieve client's fleet

`https://us-central1-lonestarmeters.cloudfunctions.net/api/planes?owner=randomGeneratedClientId`

**Method:** GET

**Auth:** Required

**Usage:** Insert the respective clientId on the owner parameter in the url.

**Success:** `Response: 200` and a JSON payload containing a [plane model](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models#plane-model) array.

**Purpose:** To get all planes that belong to a client. Ideally used on the Dashboard page showing a client's entire fleet of planes.

**Note:** For development purposes, this link can be used at the moment without any changes to receive plane data for 2 sample planes.

## Add a plane to fleet (Implemented but not yet live)

`https://us-central1-lonestarmeters.cloudfunctions.net/api/planes`

**Method:** POST

**Auth:** Required

**Usage:** Insert [plane model](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models#plane-model) as JSON payload in the body of the request. As noted in the plane model documentation, do not include the id field in the payload. If there are any other missing fields from the model, it will return an error.

**Success:** `Response: 200` and a message, `Plane added successfully.`

**Purpose:** To add a plane to one's fleet. Ideally used on the page where one adds a new plane.

# Components endpoints
These are the endpoints to access all components related data pertaining to a plane.

## Retrieve plane's components

`https://us-central1-lonestarmeters.cloudfunctions.net/api/components?planeId=planeId`

**Method:** GET

**Auth:** Required

**Usage:** Insert the respective plane id on the planeId parameter to receive the components for that respective plane.

**Success:** `Response: 200` and a JSON payload containing a [component model](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models#component-model) array.

**Purpose:** To get all the components that are registered to a plane.

**Note:** For development purposes you may use the planeId: `haiXav0EO6Q9cUf1h8e1` to get sample component data.
