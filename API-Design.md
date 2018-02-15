# General

See https://hackernoon.com/restful-api-designing-guidelines-the-best-practices-60e1d954e7c9

Please note that there may be deviations between what is recommended in the resource referenced above and what is implemented in this project. Some points of deviations are:
* All responses in this project may be returned with HTTP status code of `200`. One consequence of this is that interacting with the API using a browser keeps the browser's console neat. Clients that are consuming this API will have other ways of checking for failure other than HTTP status code.

# JSON

This talks about the format of the JSON used in this API.

See http://jsonapi.org/format/