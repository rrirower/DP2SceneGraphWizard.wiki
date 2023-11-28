## Offering subscriptions to your Roku subscribers requires the following:

1. A Subscription Server that supports [Rest API](https://aws.amazon.com/what-is/restful-api/) calls.
2. A [Roku Web Service API key](https://developer.roku.com/en-gb/docs/developer-program/roku-pay/implementation/roku-web-service.md).
3. Updates to the Wizard-generated code.  You MUST update the code, or, the code will not work correctly.

Optionally, it is highly recommended that you review the Roku tutorials [Offering Subscriptions](https://developer.roku.com/en-gb/videos/courses/rsg/subscriptions.md) and [On Device Authentication](https://developer.roku.com/en-gb/docs/developer-program/authentication/on-device-authentication.md#sample-channel) for an understanding of the workflow that is used in the generated code.

## Required code changes to the wizard-generated code:

The following section details the changes you need to make to implement a Subscription server with the Wizard-generated code.  Examples are given of the API functions that were used to simulate and test a Subscription server.  Amazon AWS was used as the test bed server and Python lambda functions were written to implement the required Rest API.

DO NOT USE THE SAMPLE FUNCTIONS AS IS.  THEY ARE NOT MEANT TO SUBSTITUTE FOR YOUR SUBSCRIPTION SERVER.  YOU WILL NEED TO IMPLEMENT YOUR OWN API FUNCTIONS WITH THE NAMES LISTED BELOW.

### Follow these steps:
 
* Edit the _SubscriptionServerApiTask.brs_ file.  At the top, you will see an array called 'm.SubscriptionServerResources'.  The array consists of 5 Rest API endpoints that you will need to define in your Subscription Server.  All API calls must return a JSON response.  The required endpoints are:

1. Name:  _validate-token_ - Passes an access token that has been stored in the Roku device registry to your Subscription server.  A match indicates that the user is entitled to view the content.  Set the 'accessToken' field in the JSON response to a new 'refresh' unique token if the tokens match.  Otherwise, set the field to an empty string.

Sample Python Lamda function that implements the _validate-token_ Rest API call:

````
import json
import uuid

def lambda_handler(event, context):
    #token = event['queryStringParameters']['accessToken']
    
    response = {}
    guid = uuid.uuid4()
    response['accessToken'] = guid.hex
    
    responseObject = {}
    responseObject['statusCode'] = 200
    responseObject['headers'] = {}
    responseObject['headers']['Content-Type'] = 'application/json'
    responseObject['body'] = json.dumps(response)
    
    return responseObject
````

2. Name: _check-linked-subscription_ - Checks your Subscription server for a valid subscription linked to the passed email address.  If you find a valid subscription on your server linked to the email, set the 'subscriptionIsLinked' field in the JSON response to "true".  Otherwise, set it to "false".

Sample Python Lamda function that implements the _check-linked-subscription_ Rest API call:

````
import json

def lambda_handler(event, context):

    response = {}
    response['subscriptionIsLinked'] = 'false'
    
    responseObject = {}
    responseObject['statusCode'] = 200
    responseObject['headers'] = {}
    responseObject['headers']['Content-Type'] = 'application/json'
    responseObject['body'] = json.dumps(response)
    
    return responseObject
````

3. Name: _validate-credentials_ - This function calls your Subscription server to validate the user's credentials.  It passes the user's email and password.  If the user's credentials are valid, set the 'credentialsValid' field in the JSON response to "true".  Otherwise, set the field to "false".

Sample Python Lamda function that implements the _validate-credentials_ Rest API call:

````
import json

def lambda_handler(event, context):

    response = {}
    response['credentialsValid'] = 'true'
    
    responseObject = {}
    responseObject['statusCode'] = 200
    responseObject['headers'] = {}
    responseObject['headers']['Content-Type'] = 'application/json'
    responseObject['body'] = json.dumps(response)
    
    return responseObject
````

4. Name: _get-access-token_ - Calls your Subscription server to get a unique access token.  You should return a unique access token in the 'accessToken' field of the JSON response.

Sample Python Lamda function that implements the _get-access-token_ Rest API call:

````
import json
import uuid

def lambda_handler(event, context):
    #token = event['queryStringParameters']['accessToken']
    
    response = {}
    guid = uuid.uuid4()
    response['accessToken'] = guid.hex
    
    responseObject = {}
    responseObject['statusCode'] = 200
    responseObject['headers'] = {}
    responseObject['headers']['Content-Type'] = 'application/json'
    responseObject['body'] = json.dumps(response)
    
    return responseObject
````

5. Name: _validate-new-order_ - Passes the user's email, first name, and last name (in that order) to your Subscription server.  You should validate the order and if it is OK, return a unique access token in the 'accessToken' field and set the 'orderIsOK' field to "true" in the JSON reponse.  Otherwise, set the 'orderIsOk' field to "false".

Sample Python Lamda function that implements the _validate-new-order_ Rest API call:

````
import json
import uuid

def lambda_handler(event, context):
    #token = event['queryStringParameters']['accessToken']
    
    response = {}
    guid = uuid.uuid4()
    response['accessToken'] = guid.hex
    response['orderIsOK'] = 'true'
    
    responseObject = {}
    responseObject['statusCode'] = 200
    responseObject['headers'] = {}
    responseObject['headers']['Content-Type'] = 'application/json'
    responseObject['body'] = json.dumps(response)
    
    return responseObject
````