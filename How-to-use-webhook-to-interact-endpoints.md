Version `1.0.0`

![Diagram](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1#R7VhNb6MwEP01HBsFHCg5pmnTPXSlSl2p29PKwQ5YdTBrnK%2F99WuDDQZTNU3Tqlqteih%2BMx7b856HIR6Yr%2Fe3HBbZd4Yw9YIx2nvg2gsC348j%2BU8hhxqJQlADKSdIO7XAA%2FmDNTjW6IYgXHYcBWNUkKILJizPcSI6GOSc7bpuK0a7qxYwxQ7wkEDqoo8EicycK5q2hm%2BYpJleOg4ua8MaGmd9kjKDiO0sCNx4YM4ZE%2FXTej%2FHVCXP5KWet3jB2myM41wcMyGoJ2wh3eizeUFE5dSrFZMRgihVz3O2JRtjWHIDG6QsYK7OIg46QdHvDTMxLsqKvpl08INi3xqb4JTgailao4s6XHcJd1HpaG9Rp7PZQsDZJkdYHdOX5l1GBH4oYKKsO6lKiWViTbW5FJw9N1z6eutaeH6kxoTSOaOMV9EBgjheJc1MyxIlMV6upAVSkuYSo3ilk5SQPL2rRteSFrNnmyzN3xZzgfcWpMm7xWyNBT9IF21thHTojXeWLmONZbYkNQb1VUib0K1a5IMWzLB4wDnEU7ueKp4HzGWyXtTEf%2FG8RTwg%2FkTxTBzxzBBi%2BSdTsVqtgmSQChQtozA6T6LBuHdLQegkejqQ5%2FAMeQ6dPP%2FICEcSuodcHNw7cpOjgpFclB9NhdF4IhMr77B7TUIco8kQN3GwBNGZuJlMj7gE0QddgmiggvaSXnGB%2Bc0WK0p0bk3XoAoBgmVWkTIeIsBkLWe5DHhF4RLTe1YSQVgn9yphRHY4dz2HJROCrS2HmWZNsOIIDsOx%2Bqu3XKgTrfep6glH6zKBeCSPtsnxaFNi%2FiuV8ioGZHKOQheHHY790OU4HKAYXL6f4vh1inGOZqorbWmyaOynQ2aBH34qukehGT5p32pwvddaqEcHe3SPOZEnUEzV4J4IK5YcPVmWNpIamEAv8lGyDU9wp68UkKdYdLSOUae3djl7hRODcUyhINtuRz5ElF7hXt2jVhJh1CvJl73rXJ9Gz7I76F6gyH%2BhAzOB6hw4gSrdNMc%2BSkrTryKlj1KNPyCbyZeSDej32%2BBE2fQD%2BZe9WnM%2B2RiBnl83vq0aS0Sv6cZWTaOhd%2BgmdGVjpPRFdQOmZ9IN8D%2Bs3JgUWrp5xMuMsWdHPv9ikw6mn9ek%2B%2B7X0Fu%2Fj8Hg97G3GHvThTedebOjP35PfYdMOi%2BRi%2FFIfrMfWRH8N1SEpt9tqo%2FT1eRoQVSuq5HToh5VUiZuSQmPrCjv7UxA7xUzObUzeS3QyaVCDtufKGv39odecPMX)

# Description
A plugin interacts with external endpoints by registering as a webhook. A webhook is registered in a plugin config and must outline the format of the transmitted data. 

The plugin webhook API is built on top of the internal webhook service. Each webhook request is performed via server-side communication. As such, every webhook invocation creates a metadata record and returns an invocation reference id.


# Usage
`api.webhooks.trigger(hookId <String>, data <String|Object>, headers <Object|{}>, queryParams <Object|null>) <Promise<Object>>`  
Attempts to trigger a webhook with the id hookId, and passes the data provided.


## This method will fail if
* There is no webhook registered with `id`
* The data provided in `data`, `headers`, or `queryParams` doesn’t adhere to the format described under the webhook registration
* There is an unexpected internal service error

## This method will succeed if
* The endpoint returns a success
* The endpoint returns a failure
* The endpoint cannot be contacted

## This method returns
```
{
  referenceId: <String>,
  status: <Number>,
  data: <Object>,
  error: <Boolean>
}
```


# Webhook Registration
Webhook registration is available via service desk with the below [Service Desk](https://coviu.atlassian.net/servicedesk/customer/portal/8/group/13/create/10094) 
```
{
  id (required), 
  url (required),
  method (required, e.g. "GET", "POST", "DELETE", "PUT")
  headers (required & pre-filled),
  queryParams: (optional),
  payloadType: "string" or "object" (ignore if payload not exist),
  "Content-Type": (optional),
}
```
## Example: JSON response body
```
{
  id: ""
  url: "https://coviu.com/api/v1/randomApi",
  method: "GET",
  headers: {},
  queryParams: ["pageNum"]
},
```

## Example: POST binary data
```
{
  id: "send-jpeg",
  url: "https://postman-echo.com/post",
  headers: {
    "Content-Type": "image/jpeg"
  },
  payload_encoding: "base64"
}
```

# Summary
Using webhooks you can:
- Hide endpoint URLs from the client app.
- Ensure that https requests made from a plugin are auditable.
- Hide sensitive request properties such as access credentials from the client app.
- Build webhook chains that use webhooks that are completely hidden from the client app.

