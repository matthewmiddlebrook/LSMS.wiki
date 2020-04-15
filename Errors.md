# General

Errors pertaining to the API are listed here. Errors will contain the response code and a message outlining what exactly went wrong. In the event that you encounter an error that is not listed here, get in touch with me, Tendaishe, so that we can work through the issue.

## Error 403

**Problem:** An unauthorized request has been made.

**Troubleshooting tips:** Make sure the authentication token is included in the request.

## Error 404

**Problem:** Trying to access a resource that does not exist.

**Troubleshooting tips:** Double check the url to make sure that it is correct. This error may also be returned by a PATCH request notifying you that the item you are trying to update does not exist. In that case, make sure that you have sent a valid id for the resource you are trying to update.

## Error 405

**Problem:** Trying to perform an action that is not allowed.

**Troubleshooting tips:** Your request is valid and has been acknowledged by the server but there is an action that it is trying to perform which is not allowed. This error will be sent back if you are trying to update certain fields which you are not allowed to alter. A good example would be trying to change the id of an object.

## Error 422

**Problem:** Missing fields from the object being sent in the request.

**Troubleshooting tips:** Double check the object that you are sending to make sure that it has all the keys listed in the [respective data model](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models).

## Error 500

**Problem:** Something has gone amiss on the server side.

**Troubleshooting tips:** Make sure that you are using the right method for whatever request that you will be making. If you are sure that it is the right method, double check your url to make sure that it is valid and you are using it in the way that is prescribed in the API documentation. If you find yourself still encountering a problem, get in touch with me because the problem may entirely exist in the server implementation instead of your interaction with the API.
