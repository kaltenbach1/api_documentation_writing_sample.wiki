This is the technical writing portfolio of Jenny Kaltenbach.

# Samples Stripe API Documentation
## Introduction
 -> What is Stripe; What's this API all about; Use this API for ... finance management of online stores ...
## How to Connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on strioe.com, to be able to get full access...

## How to Authenticate to the Stripe API
go there... do that... obtain the API key.
Stripe API supports the following types of authentications:
- bearer token ...
give an example how it looks:
"Authorization: Bearer sk_test_51NcDw4Bn5lDyVZkmdUbOJzTufZz0Jcz1VQP2Y39yEGUOJ3HhDfkBIOCGDZ5yrjvwUO22AXbRxopygKqL4tJiAEbt00lOcr2GdE" 

## Requests and Responses of the Stripe API
What are the requests you can use...
What can you expect as a response...


## Functionality
What can you do using the Stripe API?

As a developer using the Stripe API, you can:
- Check balances on a credit card 
### Balance
You can use the balance request to find out what the amount available is on a credit card...

`GET` operation is possible only for this request:

End-point for this operation:

**`{{baseUrl}}/v1/balance`**

Responses will return standard codes.
Response Code `Code 200: OK`

Response Code `401 Unauthorized`
{
    "error": {
        "message": "Invalid API Key provided: <BearerT*ken>",
        "type": "invalid_request_error"
    }
}

#### Parameters
<parameter 1> - this is when you should use it; type; optional/required; 

- ... balance transactions
- Charges