# Access
The Memrise API was designed for internal use only.  It currently has no limitations on its use like authentication and rate limiting.  Please use the API responsibly to avoid overwhelming Memrise's servers.

# Endpoints
The following URLs provide access to Memrise data:
* [/api/thing/get](#thing-get)

## /api/thing/get
Returns a specified number of "high-value" Bitlinks that are popular across bitly at this particular moment.
### Parameters
limit - the maximum number of high-value links to return.
### Example Request
`API Address: https://api-ssl.bitly.com`
`GET /v3/highvalue?access_token=ACCESS_TOKEN&limit=2`
### Example Response
`{`
  `"data": {`
    `"params": {`
      `"lang": "en",`
      `"limit": 2`
    `},`
    `"values": [`
      `"http://bit.ly/Shd5nT",`
      `"http://bit.ly/VJqu9q"`
    `]`
  `},`
  `"status_code": 200,`
  `"status_txt": "OK"`
`}`