## Offering subscriptions to your Roku subscribers requires the following:

1. A Subscription Server that supports [Rest API](https://aws.amazon.com/what-is/restful-api/) calls.
2. A [Roku Web Service API key](https://developer.roku.com/en-gb/docs/developer-program/roku-pay/implementation/roku-web-service.md).
3. Updates to the Wizard-generated code.  You MUST update the code, or, the code will not work correctly.

Optionally, it is highly recommended that you review the Roku tutorials [Offering Subscriptions](https://developer.roku.com/en-gb/videos/courses/rsg/subscriptions.md) and [On Device Authentication](https://developer.roku.com/en-gb/docs/developer-program/authentication/on-device-authentication.md#sample-channel) for an understanding of the workflow that is used in the generated code.

## Required code changes to the wizard-generated code:

* Edit the _SubscriptionServerApiTask.brs_ file.  At the top, you will see an array called 'm.SubscriptionServerResources'.  The array consists of 5 Rest API endpoints that you will need to define in your Subscription Server.  All API call must return a JSON response.  They consist of:

1. _validate-token_ - Compares an access token that has been stored in the Roku device registry against your Subscription server.  A match indicates that the user is entitled to view the content.  Return a new 'refresh' unique token if the tokens match.  Otherwise, return an empty string.

Sample Python Lamda function that implements the validate-token Rest API call:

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