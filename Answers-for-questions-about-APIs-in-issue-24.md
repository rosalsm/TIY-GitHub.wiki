#### How do I make API requests?

GET - Reads a resource. Returns HTTP 200 on success.

#### What is the base URL for all requests?

https://openapi.etsy.com/v2/listings/:listing_id

 :listing_id is the unique id of resources and we have to change it for the correct placeholder  before making a call
	
#### Are there any headers or query parameters required?

Yes, we need query parameters of the URL itself or as POST parameters. Those parameters are: string, int, epoch, float, boolean, user_id_or_name, shop_id_or_name, team_id_or_name,etc. 

#### What kind of response should I expect?

The response format will be wrapped in a standard structure like:

```
{
     "count":integer,
     "results": [
         { result object }
     ],
     "params": { parameters },
     "type":result type
}
```

Where `count` specified the total number of results available for this call.
`results` will be and array fo results.
`params` will be the parameters that were passed in the request.
`type` specified the type of objects in the results array.