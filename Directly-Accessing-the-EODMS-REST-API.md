## Table of Contents
- [REST API (RAPI) Documentation](#rest-api-rapi-documentation)
  - [RAPI - Metadata](#rapi---metadata)
    - [URL](#url)
    - [Parameters](#parameters)
    - [Returns](#returns)
  - [RAPI - OpenSearch](#rapi---opensearch)
    - [Description Document](#description-document)
      - [URL](#url-1)
      - [Parameters](#parameters-1)
      - [Returns](#returns-1)
    - [Search](#search)
      - [URL](#url-2)
      - [Parameters](#parameters-2)
      - [Return](#return)
      - [Examples](#examples)
  - [RAPI - Collections](#rapi---collections)
    - [URL](#url-3)
    - [Parameters](#parameters-3)
    - [Returns](#returns-2)
    - [Collection ID](#collection-id)
      - [URL](#url-4)
      - [Parameters](#parameters-4)
      - [Returns](#returns-3)
      - [Example](#example)
  - [RAPI - Direct Record Access](#rapi---direct-record-access)
    - [URL](#url-5)
    - [Parameters](#parameters-5)
    - [Returns](#returns-4)
    - [Example](#example-1)
  - [RAPI - Advanced Search](#rapi---advanced-search)
    - [Advanced Search GET Request](#advanced-search-get-request)
      - [GET Request URL](#get-request-url)
      - [Parameters](#parameters-6)
      - [Returns](#returns-5)
      - [Examples](#examples-1)
    - [Advanced Search POST Request](#advanced-search-post-request)
      - [POST Request URL](#post-request-url)
      - [Parameters](#parameters-7)
      - [Returns](#returns-6)
    - [Retrieve a Recent Search](#retrieve-a-recent-search)
      - [GET Request URL](#get-request-url-1)
      - [Parameters](#parameters-8)
      - [Returns](#returns-7)
    - [Cancel a Recent Search](#cancel-a-recent-search)
      - [DELETE Request URL](#delete-request-url)
      - [Parameters](#parameters-9)
      - [Returns](#returns-8)
    - [Retrieve the Status of a Search](#retrieve-the-status-of-a-search)
      - [GET Request URL](#get-request-url-2)
      - [Parameters](#parameters-10)
      - [Returns](#returns-9)
  - [RAPI - Order Destinations](#rapi---order-destinations)
    - [Order Destination JSON](#order-destination-json)
    - [Retrieve a List of Destinations for Profile](#retrieve-a-list-of-destinations-for-profile)
      - [GET Request URL](#get-request-url-3)
      - [Parameters](#parameters-11)
      - [Returns](#returns-10)
    - [Create New Destination](#create-new-destination)
      - [POST Request URL](#post-request-url-1)
      - [Parameters](#parameters-12)
      - [Returns](#returns-11)
    - [Retrieve a Specific Destination](#retrieve-a-specific-destination)
      - [GET Request URL](#get-request-url-4)
      - [Parameters](#parameters-13)
      - [Returns](#returns-12)
    - [Modify a Destination](#modify-a-destination)
      - [PUT Request URL](#put-request-url)
      - [Parameters](#parameters-14)
      - [Returns](#returns-13)
    - [Delete a Destination](#delete-a-destination)
      - [DELETE Request URL](#delete-request-url-1)
      - [Parameters](#parameters-15)
      - [Returns](#returns-14)
  - [RAPI - Ordering](#rapi---ordering)
    - [Retrieve Order Parameters for a Collection](#retrieve-order-parameters-for-a-collection)
      - [GET Request URL](#get-request-url-5)
      - [Parameters](#parameters-16)
      - [Returns](#returns-15)
      - [Examples](#examples-2)
    - [Create/Send an Order](#createsend-an-order)
      - [POST Request URL](#post-request-url-2)
      - [Parameters](#parameters-17)
      - [Returns](#returns-16)
      - [Examples](#examples-3)
    - [Request the Status of an Order Item](#request-the-status-of-an-order-item)
      - [GET Request URL](#get-request-url-6)
      - [Parameters](#parameters-18)
      - [Returns](#returns-17)
    - [Remove an Order Item](#remove-an-order-item)
      - [DELETE Request URL](#delete-request-url-2)
      - [Parameters](#parameters-19)
      - [Returns](#returns-18)
  - [RAPI - "As-Is" Ordering](#rapi---as-is-ordering)
    - [Create/Send a New Order](#createsend-a-new-order)
      - [GET Request URL](#get-request-url-7)
      - [Parameters](#parameters-20)
      - [Returns](#returns-19)
- [Addition Information](#addition-information)
  - [Date/Time Format](#datetime-format)
  - [Metadata Expression Language](#metadata-expression-language)
    - [String Literals](#string-literals)
    - [Numeric Literals](#numeric-literals)
    - [Date/Time Literals](#datetime-literals)
    - [Time Duration Literals](#time-duration-literals)
    - [Geometry Literals](#geometry-literals)
    - [Search Fields](#search-fields)
    - [Comparisons and Expressions](#comparisons-and-expressions)
    - [Operators](#operators)
    - [Wildcards](#wildcards)
    - [Expression Language Examples](#expression-language-examples)
    - [Order Statuses](#order-statuses)
- [RAPI Examples](#rapi-examples)
  - [Query Examples](#query-examples)
    - [Example 1 - First 20 RCM Images](#example-1---first-20-rcm-images)
    - [Example 2 - Air Photo](#example-2---air-photo)
    - [Example 3 - RCM Images within Dates](#example-3---rcm-images-within-dates)
    - [Example 4 - RCM Images Intersecting AOI](#example-4---rcm-images-intersecting-aoi)
    - [Example 5 - Hit Count](#example-5---hit-count)
    - [Example 6 - Radarsat-1 Images Intersecting AOI](#example-6---radarsat-1-images-intersecting-aoi)
    - [Example 7 - RCM Images with Specific Incidence Angles](#example-7---rcm-images-with-specific-incidence-angles)

# REST API (RAPI) Documentation

The EODMS exposes an HTTP/HTTPS application programming interface (API) for third-party application developers to make use of its services. This interface is based on REST (REpresentational State Transfer) principles, a fundamental paradigm of the World Wide Web. Selected WES services are exposed as "resources", each with a small set of well-defined operations that can be performed on them, typically: create; retrieve; update; and, delete. Resource representations reference other resources using URLs in the same way that traditional hypertext documents reference other documents.

**NOTE**: Using the RAPI requires an EODMS account.

## RAPI - Metadata

This entry point retrieves information about the REST API itself. Note that the request can be made over plaintext HTTP even if *httpsRequired* is true.

### URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/metadata

### Parameters

There are no parameters for this service.

### Returns

A JSON object containing the following keys:

| Key                | Description                                                                                                                                |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| *apiVersion*       | Always "1.0.0" at present. In future this version number will be incremented according to the significance of changes made.                |
| *httpsRequired*    | "true" if connections to this server are only permitted over HTTPS (HTTP over SSL - Secure Sockets Layer).                                 |
| *certificateLogin* | "true" if clients may use PKI certificates to log in to the REST API, otherwise "false".                                                   |
| *basicAuthLogin*   | "true" if clients may use a username and password combination to log in to the REST API with HTTP basic authentication, otherwise "false". |

## RAPI - OpenSearch

### Description Document

#### URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/opensearch/dd

#### Parameters

There are no parameters for this service.

#### Returns

An XML document formatted as per the specification at http://opensearch.org.

### Search

#### URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/opensearch/search

#### Parameters

| Parameter          | Description                                                                                                                                                                                                                                                             |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *q*                | An optional space-separated set of search terms that will be looked for in certain text fields of the collection.                                                                                                                                                       |
| *bbox*             | An optional comma-separated list of four coordinates, specifying respectively the west longitude, south latitude, east longitude and north latitude within which the search should be conducted (the "bounding box"). The bounding box can be at most 180 degrees wide. |
| *lat*, *lon*       | Center latitude and longitude for a search, expressed in decimal degrees with negative values meaning south and west respectively. *Lat* and *lon* are both optional. However, if only one of *lat* and *lon* is specified, it is ignored.                              |
| *geom*             | An explicit geometry in WKT format, as per http://en.wikipedia.org/wiki/Well-known_text, may be specified using this parameter. Point, LineString and Polygon geometries are supported.                                                                                 |
| *loc*              | The name of a location around which the search will be centered. This name is looked up in the WES Gazetteer and then the most probable match is used.                                                                                                                  |
| *rad*              | Radius for the search, applying to the case where *lat/lon*, *geom*, or *loc* is specified. In both cases *rad* becomes a kind of "buffer" around the point or geometry. It is expressed in meters (optional, default 100000).                                                  |
| *dtstart*, *dtend* | These two optional parameters can be set to date/time values (see [Date/Time Format](#datetime-format)) to control the oldest and/or newest search results that will be retrieved. A missing *dtstart* parameter means the earliest date will be unrestricted, and similarly for *dtend*.          |
| *resultField*      | This parameter may be specified zero or more times to request that additional metadata fields be included in the result set. A certain standard set of fields is always produced; these ones are in addition.<br><br>As an alternative to specifying *resultField* multiple times, the REST API supports a comma-separated list of properties on one *resultField* parameter. |
| *count*            | This integer value, defaulting to 20, controls the number of results that will be retrieved. It can be considered to be a "page size". |
| *startPage*        | This integer value, defaulting to 1, is the 1-based index of the first page of results to retrieve. That is, the first result will be numbered (*count* * (*startPage* - 1)) + 1. |
| *format*           | One of "json", "atom", "rss", "xml", "html" or "kml", specifying the format in which search results will be retrieved. |
| *css*              | If the "html" format is chosen, this parameter can be used to specify the stylesheet that will be referenced by the generated HTML, overriding the default one supplied by the REST API. |

Note that although <code>q</code>, <code>bbox</code>, <code>lat</code>, <code>lon</code>, <code>geom</code>, <code>loc</code>, <code>dtstart</code> and <code>dtend</code> are all optional, at least one of them must be specified on any given search.

The <code>bbox</code>, <code>lat</code>/<code>lon</code>, <code>geom</code>, and <code>loc</code> parameters are mutually exclusive. If a <code>bbox</code> is specified it is used as the bounding box, otherwise if both <code>lat</code> and <code>lon</code> are specified they are used as the search center point. Otherwise <code>geom</code> looked for and used as the search geometry. Only if none of the preceding parameters are provided is the <code>loc</code> parameter examined and used as the search area.

#### Return

N/A

#### Examples

| URL | Description |
|-----|-------------|
| GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/opensearch/search?q=* | Returns the first 20 records in the OpenSearch. |
| GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/opensearch/search?q=IDX_SENSOR.SENSOR_NAME=RADARSAT-2&bbox=-75.71,45.42,-75.69,45.43 | Gets the first 20 Radarsat-2 records that intersect a bounding box. |

## RAPI - Collections

This entry point allows the client to query the set of collections that are available to search with the Advanced Search portion of the API.

### URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/collections

### Parameters

| Parameter | Description                      |
|-----------|----------------------------------|
| *format*  | Either "json", "html", or "xml". |
| *css*     | If the "html" format is chosen, this parameter can be used to specify the stylesheet that will be referenced by the generated HTML, overriding the default one supplied by the REST API. |

### Returns

A JSON, HTML, or XML document consisting of a top-level array of collection representations:

| Key            | Description                                                                           |
|----------------|---------------------------------------------------------------------------------------|
| *collectionId* | This is the unique identifier by which the collection is known throughout the system. |
| *title*        | This is a human-readable name for the collection. |
| *description*  | If available, this is a lengthier description of the collection. |
| *url*          | This is a URL that may be consulted to get details on the collection (see GET <code>/collections/{collectionId}</code>). |
| *children*     | If applicable, this is an array of Collection objects that are logically "within" this collection. In this way, a tree-shaped hierarchy is formed. |

Those which represent groups of underlying collections will have a "children" attribute listing those.

### Collection ID

Gets the set of search and result fields for the collection with ID *{collectionId}*.

#### URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/collections/{collectionId}

#### Parameters

| Parameter  | Description                      |
|------------|----------------------------------|
| *format*   | Either "json", "html", or "xml". |
| *css*      | If the "html" format is chosen, this parameter can be used to specify the stylesheet that will be referenced by the generated HTML, overriding the default one supplied by the REST API. |

#### Returns

A JSON, HTML, or XML document containing lists of search and result fields:

| Key            | Description                                                                                                                      |
|----------------|----------------------------------------------------------------------------------------------------------------------------------|
| *searchFields* | This is an array of Collection Search Field objects representing the collection attributes that may be used in a search request. |
| *resultFields* | This is an array of Collection Result Field objects describing the available result attributes for a search. |


#### Example

| URL | Description |
|-----|-------------|
| GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/collections/RCMImageProducts?format=json | Returns, in JSON format, the available search fields and result fields for RCMImageProducts collection. |

## RAPI - Direct Record Access

If the client knows the exact record ID of interest, whether by a previous search or some other means, it is possible to retrieve that result directly without executing a search operation.

### URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/record/{collectionId}/{recordId}

### Parameters

| Parameter  | Description                                                                                                                 |
|------------|-----------------------------------------------------------------------------------------------------------------------------|
| *format*   | One of "json", "atom", "rss", "kml", "xml", or "html", requesting that the result be retrieved in the corresponding format. |
| *css*      | If the "html" format is chosen, this parameter can be used to specify the stylesheet that will be referenced by the generated HTML, overriding the default one supplied by the REST API. |

### Returns

For each of the formats except JSON, the result will be an array containing one result in the requested format. In the JSON format, the result will not be nested within an array.

### Example

| URL | Description |
|-----|-------------|
| GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/record/RCMImageProducts/7542641?format=json | Returns, in JSON format, the record information for the RCM image product with Record ID 7542641.|

## RAPI - Advanced Search

### Advanced Search GET Request

This entry point initiates a new search using the query parameters given on the request and gets a block of results.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search

#### Parameters

| Parameter     | Description                                                                                     |
|---------------|-------------------------------------------------------------------------------------------------|
| <a name="get-collection"></a>*collection*  | This parameter must be specified exactly once to select the collection that should be searched. |
| <a name="get-query"></a>*query*       | This is an optional Metadata Expression Language query (see [Metadata Expression Language](#metadata-expression-language)). |
| <a name="get-resultfield"></a>*resultField* | This parameter may be specified zero or more times to request that additional metadata fields be included in the result set. A certain standard set of fields is always produced; these ones are in addition.<br><br>As an alternative to specifying *resultField* multiple times, the REST API supports a comma-separated list of properties on one *resultField* parameter. |
| <a name="get-resultprop"></a>*resultProp*  | This parameter may be specified zero or more times to request that additional metadata fields (any that have the given properties on them) be included in the result set. A certain standard set of fields is always produced; these ones are in addition.<br><br>As an alternative to specifying *resultProp* multiple times, the REST API supports a comma-separated list of properties on one *resultProp* parameter. |
| <a name="get-firstresult"></a>*firstResult* | This value will set the starting point of the search query. The default is 1. |
| <a name="get-maxresults"></a>*maxResults*  | The maximum number of results that can be retrieved as a result of the query. The default is 20. |
| <a name="get-block"></a>*block*       | "true" if the request should wait for the requested number of results to become available before returning, otherwise "false" (default "true"). |
| <a name="get-format"></a>*format*      | One of "json", "atom", "rss", "kml", "xml", or "html", requesting that search results be retrieved in the corresponding format. |
| <a name="get-css"></a>*css*         | If the "html" format is chosen, this parameter can be used to specify the stylesheet that will be referenced by the generated HTML, overriding the default one supplied by the REST API. |
| <a name="get-hitcount"></a>*hitCount*    | If set to "true", only the hit count for the search query will be returned, no results (only available if *format* is set to `json`). |

#### Returns

A collection of search results in the requested format.

#### Examples

See [Query Examples](#query-examples) in the Examples section.

### Advanced Search POST Request

This entry point initiates a new search using the parameters given in the request.

#### POST Request URL

POST https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search

#### Parameters

The body of the POST request must be of Content-Type application/x-www-form-urlencoded. It consists of a sequence of ```parameter=value``` statements. The following parameters are supported:

| Parameter     | Description                                                                                     |
|---------------|-------------------------------------------------------------------------------------------------|
| *collection*  | This parameter must be specified exactly once to select the collection that should be searched. |
| *query*       | This is an optional Metadata Expression Language query as described in [Metadata Expression Language](#metadata-expression-language). |
| *resultField* | This parameter may be specified zero or more times to request that additional metadata fields be included in the result set. A certain standard set of fields is always produced; these ones are in addition.<br><br>As an alternative to specifying *resultField* multiple times, the REST API supports a comma-separated list of properties on one *resultField* parameter. |
| *resultProp*  | This parameter may be specified zero or more times to request that additional metadata fields (those tagged with the given properties) be included in the result set. A certain standard set of fields is always produced; these ones are in addition.<br><br>As an alternative to specifying *resultProp* multiple times, the REST API supports a comma-separated list of properties on one *resultProp* parameter. |
| *firstResult* | The 1-based index of the first search result of interest (default 1). |
| *maxResults*  | The maximum number of results that can be retrieved as a result of the query. The default is 100. |

#### Returns

A text/plain response where the body is the unique identifier assigned to the new search.

### Retrieve a Recent Search

Given the ID of a recent search, this entry point retrieves a subset of the results.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search/{searchId}

#### Parameters

| Parameter     | Description                                                           |
|---------------|-----------------------------------------------------------------------|
| *firstResult* | The 1-based index of the first search result of interest (default 1). |
| *maxResults*  | The number of results to return, at most (default 20). |
| *block*       | "true" if the request should wait for the requested number of results to become available before returning, otherwise "false" (default "true"). |
| *format*      | One of "json", "atom", "rss", "kml", "xml", or "html", requesting that search results be retrieved in the corresponding format. |
| *css*         | If the "html" format is chosen, this parameter can be used to specify the stylesheet that will be referenced by the generated HTML, overriding the default one supplied by the REST API. |

#### Returns

A collection of search results in the requested format.

### Cancel a Recent Search

This attempts to cancel the recent search with the given ID.

#### DELETE Request URL

DELETE https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search/{searchId}

#### Parameters

There are no parameters for this service.

#### Returns

Nothing is returned.

### Retrieve the Status of a Search

This entry point allows the client to request the status of a recent search.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search/{searchId}/status

#### Parameters

There are no parameters.

#### Returns

A JSON object with the following attributes:

| Keys       | Description                                      |
|------------|--------------------------------------------------|
| *id*       | The unique ID of the search.                     |
| *complete* | "true" if the search has finished its execution. |
| *failed*   | "true" if the search did not execute correctly.  |

## RAPI - Order Destinations

The various order destination entry points are provided for convenience. It is not necessary to create any order destinations to successfully submit an order.

### Order Destination JSON

All Order Destination JSON results contain the same keys and values.

The Order Destination object has subtypes FTP and Physical. Every object has two attributes:

| Key    | Description                     |
|--------|---------------------------------|
| *type* | Either "FTP" or "Physical", and |
| *name* | A brief human-readable name given to this FTP location. |

The remaining attributes depend on the type.

Additional "FTP" Attributes:

| Key           | Description                                               |
|---------------|-----------------------------------------------------------|
| *hostname*    | The fully qualified domain name of the target FTP server. |
| *username*    | The username used to log in to the target FTP server.     |
| *password*    | The password used to log in to the target FTP server.     |
| *stringValue* | A readable string representation of the whole object, typically <code>ftp://{user}@{host}/{path}</code> (server to client only). |
| *path*        | After logging in to the FTP server, change directory to this path (optional; default is the root directory). |
| *canEdit*     | "true" if the currently connected user is allowed to modify the properties of this Order Destination object (server to client only). |

Additional "Physical" Attributes:

| Key              | Description                                                     |
|------------------|-----------------------------------------------------------------|
| *customerName*   | The name of the customer who will receive the order (required). |
| *contactEmail*   | An email address that can be used to contact the customer if necessary (required). |
| *organization*   | The names of any organization and organizational units necessary to identify the delivery location (optional). |
| *phone*          | A phone number that can be used to contact the customer if necessary (optional). |
| *addr1*          | The first line of the physical delivery address (required). |
| *addr2*          | The second line of the physical delivery address (optional). |
| *addr3*          | The third line of the physical delivery address (optional). |
| *city*           | The city or other community of the physical delivery address (required). |
| *stateProv*      | The name or code identifying the state or other administrative region required for the physical delivery address (required for most countries). |
| *country*        | The name of the country to which the product is to be delivered (required). |
| *postalCode*     | Any code that is necessary for the postal system to successfully deliver the product (required for many countries). |
| *classification* | This is the security classification of the physical address (optional). |


### Retrieve a List of Destinations for Profile

This entry point requests a list of order destinations associated with the profile of the currently logged-in user, optionally filtered down to just those that apply to a given record of a given collection.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/destinations

#### Parameters

| Parameter    | Description                                                    |
|--------------|----------------------------------------------------------------|
| *collection* | The collection for which the order destinations must be valid. |
| *recordId*   | The unique ID of the record for which the order destinations must be valid. |

If either parameter is specified, then both must be. Specifying neither brings back the complete list of order destinations for the user.

#### Returns

A JSON array of order destination objects (see [Order Destination JSON](#order-destination-json) section).

### Create New Destination

#### POST Request URL

https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/destinations

#### Parameters

The Content-Type of the request must be ```application/json```, and the request body must contain a JSON object describing the new order destination (see [Order Destination JSON](#order-destination-json) section).

#### Returns

No return values.

### Retrieve a Specific Destination

This retrieves the single order destination object with the given type and name.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/destinations/{type}/{name}

#### Parameters

No parameters

#### Returns

A JSON object consisting of a single order destination (see [Order Destination JSON](#order-destination-json) section).

### Modify a Destination

This entry point is used to modify the properties of the order destination object with the given type and name.

#### PUT Request URL

PUT https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/destinations/{type}/{name}

#### Parameters

The Content-Type of the request must be ```application/json```, and the request body must contain a JSON object describing the updated order destination (see [Order Destination JSON](#order-destination-json) section).

#### Returns

No return.

### Delete a Destination

This entry point deletes the order destination object with the given type and name.

#### DELETE Request URL

DELETE https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/destinations/{type}/{name}

#### Parameters

No parameters

#### Returns

No return

## RAPI - Ordering

### Retrieve Order Parameters for a Collection

This entry point retrieves the set of parameters that may or must be supplied when ordering the given record from the given collection.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/params/{collectionId}/{recordId}

#### Parameters

No parameters

#### Returns

A JSON Order Parameters object with the following keys:

| Key           | Description                                                         |
|---------------|---------------------------------------------------------------------|
| *productSize* | For certain collections, this will be populated with the data product's size in bytes, if known. For others, it will be zero. |
| *parameters*  | An array of objects where each element is an Order Parameter Field. |

#### Examples

<table style="width: 95%">
	<tr>
		<td style="text-align: center;">
			<b>URL</b>
		</td>
		<td style="text-align: center;">
			<b>Return</b>
		</td>
	</tr>
	<tr>
		<td style="vertical-align: top;">
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/params/NAPL/75415">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/params/NAPL/75415
			</a>
		</td>
		<td style="vertical-align: top;">
			<pre class=" language-json">
<code class=" language-json">{
    "parameters": [
        {
            "title": "Packaging Format",
            "internalName": "packagingFormat",
            "description": "Packaging Format",
            "choices": [
                {
                    "title": "Zip",
                    "systemDefault": true,
                    "userDefault": false,
                    "value": "ZIP"
                },
				.
				.
				.
            ],
            "allowMultiple": false
        },
        {
            "title": "Media Type",
            "internalName": "MediaType",
            "description": "Media Type",
            "choices": [
                {
                    "title": "Digital",
                    "systemDefault": true,
                    "userDefault": false,
                    "value": "DIGITAL",
                    "parameters": [
                        {
                            "title": "Image Format",
                            "internalName": "ImageFormat",
                            "description": "Image Format",
                            "choices": [
                                {
                                    "title": "JPEG",
                                    "systemDefault": false,
                                    "userDefault": false,
                                    "value": "JPEG",
                                    "parameters": [
                                        {
                                            "title": "Level of Compression",
                                            "internalName": "Compression",
                                            "description": "Level of Compression",
                                            "choices": [
                                                {
                                                    "title": "Low",
                                                    "systemDefault": false,
                                                    "userDefault": false,
                                                    "value": "10"
                                                },
                                                .
												.
												.
                                            ],
                                            "allowMultiple": false
                                        }
                                    ]
                                },
                                .
								.
								.
                            ],
                            "allowMultiple": false
                        },
                        .
						.
						.
                    ]
                },
                .
				.
				.
            ],
            "allowMultiple": false
        },
        .
		.
		.
    ],
    "productSize": "50331648"
}</code>
			</pre>
		</td>
	</tr>
</table>

### Create/Send an Order

This is used to create a new order in the system.

#### POST Request URL

POST https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order

#### Parameters

The Content-Type of the request must be ```application/json```, and the request body must contain a JSON object with the following attributes:

<table style="width: 95%">
	<tr>
		<td style="text-align: center;">
			<b>Parameter</b>
		</td>
		<td style="text-align: center;">
			<b>Description</b>
		</td>
	</tr>
	<tr>
		<td style="vertical-align: top;">
			<i>destinations</i>
		</td>
		<td>
			This is the JSON representation of an array of order destinations, each formatted as per Section <a href="#order-destination-json">Order Destination JSON</a>.<br>Entries marked "server to client only" should not be supplied.
		</td>
	</tr>
	<tr>
		<td style="vertical-align: top;">
			<i>items</i>
		</td>
		<td>
			This is a JSON array where each element is a JSON object with the following attributes:
			<table>
				<tr>
					<td style="text-align: center;">
						<b>Parameter</b>
					</td>
					<td style="text-align: center;">
						<b>Description</b>
					</td>
				</tr>
				<tr>
					<td style="vertical-align: top;">
						<i>collectionId</i>
					</td>
					<td>
						The unique ID of the collection from which to order this item.
					</td>
				</tr>
				<tr>
					<td style="vertical-align: top;">
						<i>recordId</i>
					</td>
					<td>
						The unique ID of the record to order from the given collection.
					</td>
				</tr>
				<tr>
					<td style="vertical-align: top;">
						<i>priority</i>
					</td>
					<td>
						One of "Low", "Medium", "High" or "Urgent" (default "Medium").
					</td>
				</tr>
				<tr>
					<td style="vertical-align: top;">
						<i>parameters</i>
					</td>
					<td>
						This is a JSON object where each attribute is the <i>internalName</i> of an order parameter, and the value of the attribute is the value of that parameter. The value can either be a simple string or a JSON array of strings. In the latter case each element of the array represents one value of a multi-valued parameter.
					</td>
				</tr>
			</table>
		</td>
	</tr>
</table>

#### Returns

The body of the response will be a JSON object with one attribute 'items', which is a JSON array where each element is a JSON object with the following attributes:

| Key            | Description                                      |
|----------------|--------------------------------------------------|
| *orderId*      | A unique ID assigned to the order by the server. |
| *itemId*       | This is the server-assigned unique ID of the particular tem, which can be used later for querying order status. |
| *collectionId* | The unique ID of a Collection from which the item has been ordered. |
| *recordId*     | The unique ID of the record ordered from the given Collection. |
| *status*       | A string describing the current status of the order for this particular item. |

#### Examples

<table style="width: 95%">
	<tr>
		<td style="text-align: center;">
			<b>URL</b>
		</td>
		<td style="text-align: center;">
			<b>POST Request</b>
		</td>
		<td style="text-align: center;">
			<b>Return</b>
		</td>
	</tr>
	<tr>
		<td style="vertical-align: top;">
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order
			</a>
		</td>
		<td style="vertical-align: top;">
			<pre class=" language-json">
<code class=" language-json">{
	"destinations": [],
	"items": [
		{
			"collectionId": "NAPL", 
			"recordId": "75415", 
			"parameters": [
				{
					"MediaType": "DIGITAL"
				}
			]
		}
	]
}</code>
			</pre>
		</td>
		<td style="vertical-align: top;">
			<pre class=" language-json">
<code class=" language-json">{
	"items": [
		{
			"recordId": "75415",
			"status": "SUBMITTED",
			"collectionId": "NAPL",
			"itemId": "186205",
			"orderId": "39039"
		}
	]
}</code>
			</pre>
		</td>
	</tr>
</table>

### Request the Status of an Order Item

This entry point is used to request the statuses of a set of orders.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order

#### Parameters

All parameters are optional, however, be aware that they work across the entire history of orders for the user so the set of results could be large.

| Parameter        | Description                                                                                                    |
|------------------|----------------------------------------------------------------------------------------------------------------|
| *itemId*         | This is the Order Item ID of an item for which the status is desired, as in the response to ```POST /order``` (optional). |
| *orderId*        | The Order ID of an order for which the status is desired (optional). |
| *dtstart, dtend* | These two parameters can be set to date/time values (see [Date/Time Format](#datetime-format)) to control the oldest and/or newest order status that will be returned. It is an error to specify just one of *dtstart* and *dtend*; either both must be specified or neither can be. |
| *maxOrders*      | The maximum number of orders to include in the results. |

#### Returns

The body of the response will be a JSON object with one attribute items, which is a JSON array where each element is a JSON object:

<table>
	<tr>
		<td style="text-align: center;">
			<b>Parameter</b>
		</td>
		<td style="text-align: center;">
			<b>Description</b>
		</td>
	</tr>
	<tr>
		<td>
			<i>orderId</i>
		</td>
		<td>
			The server-assigned unique ID of the order within the WES system.
		</td>
	</tr>
	<tr>
		<td>
			<i>itemId</i>
		</td>
		<td>
			The server-assigned unique ID of this particular order item.
		</td>
	</tr>
	<tr>
		<td>
			<i>dateSubmitted</i>
		</td>
		<td>
			When the order was originally submitted.
		</td>
	</tr>
	<tr>
		<td>
			<i>dateUpdated</i>
		</td>
		<td>
			When the order was most recently updated.
		</td>
	</tr>
	<tr>
		<td>
			<i>status</i>
		</td>
		<td>
			For a list of Order Statuses, see [Order Status](#order-statuses).
		</td>
	</tr>
	<tr>
		<td>
			<i>statusMessage</i>
		</td>
		<td>
			This is a human-readable English form of the status code, for example, "Item has been sent to destination(s)".
		</td>
	</tr>
	<tr>
		<td>
			<i>collectionId</i>
		</td>
		<td>
			The ID of the collection from which the item was ordered.
		</td>
	</tr>
	<tr>
		<td>
			<i>recordId</i>
		</td>
		<td>
			The ID of the item originally requested from the collection.
		</td>
	</tr>
	<tr>
		<td>
			<i>name</i>
		</td>
		<td>
			For certain collections and certain products, this is the name associated with the product.
		</td>
	</tr>
	<tr>
		<td>
			<i>thumbview</i>
		</td>
		<td>
			If available, this is an absolute URL that can be queried to get a small image of the data product.
		</td>
	</tr>
	<tr>
		<td>
			<i>priority</i>
		</td>
		<td>
			One of "Low", "Medium", "High" or "Urgent". Queued orders with the highest priority will be processed first.
		</td>
	</tr>
	<tr>
		<td>
			<i>userDisplayName</i>
		</td>
		<td>
			The friendly name (typically "Givenname Surname") of the user who placed the order.
		</td>
	</tr>
	<tr>
		<td>
			<i>resourceUrl</i>
		</td>
		<td>
			This is an absolute URL linking to this individual order item, i.e., <code>http://{server}/wes/rapi/order/{orderId}/{itemId}</code>.
		</td>
	</tr>
	<tr>
		<td>
			<i>destinations</i>
		</td>
		<td>
			This is an array of objects, each of which has two attributes:
			<table>
				<tr>
					<td>
						<i>type</i>
					</td>
					<td>
						Presently, either "FTP" or "Physical".
					</td>
				</tr>
				<tr>
					<td>
						<i>stringValue</i>
					</td>
					<td>
						A textual representation of the destination to which the ordered product has been or will be sent; typically <code>ftp://{user}@{host}/{path}</code>.
					</td>
				</tr>
			</table>
		</td>
	</tr>
	<tr>
		<td>
			<i>parameters</i>
		</td>
		<td>
			This is an object where each attribute is the name of an order parameter, and the value of that attribute is the corresponding parameter value.
		</td>
	</tr>
	<tr>
		<td>
			<i>manifest</i>
		</td>
		<td>
			If available, this is an object where the attributes are the names of files delivered, and the values of those attributes are the corresponding file sizes.
		</td>
	</tr>
</table>

### Remove an Order Item

The order of a particular item can be cancelled using this entry point.

#### DELETE Request URL

DELETE https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/{orderId}/{itemId}

#### Parameters

No parameters

#### Returns

No return

## RAPI - "As-Is" Ordering

### Create/Send a New Order

Like POST ```/order```, this is used to create a new order in the system.

#### GET Request URL

GET https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/order/direct

#### Parameters

| Parameter     | Description                                                    |
|---------------|----------------------------------------------------------------|
| *collection*  | The unique ID of the collection from which to order this item. |
| *recordId*    | The unique ID of the record to order from the given collection. |
| *destination* | This is a string representation of an order destination, formatted like the stringValue element described in [Order Destination JSON](#order-destination-json). For example, ```ftp://user:pass@dom.ain/path```. |
| *priority*    | One of "Low", "Medium", "High" or "Urgent" (default "Medium"). |

#### Returns

The body of the response will be a JSON object with one attribute 'items', which is a JSON array where each element is a JSON object with the following attributes:

| Parameter      | Description                                      |
|----------------|--------------------------------------------------|
| *orderId*      | A unique ID assigned to the order by the server. |
| *itemId*       | This is the server-assigned unique ID of the particular item, which can be used later for querying order status. |
| *collectionId* | The unique ID of a Collection from which the item has been ordered. |
| *recordId*     | The unique ID of the record ordered from the given Collection. |
| *status*       | A string describing the current status of the order for this particular item. |

# Addition Information

## Date/Time Format

Whenever a date/time value is used in the REST API, it is represented in one of the formats in the restricted profile of ISO 8601 defined by http://www.w3.org/TR/NOTE-datetime.

The general format is <code>YYYY-MM-DDThh:mm:ssTZ</code>, where:

<table>
	<tr style="border: none; background-color: transparent;">
		<td style="border: none; vertical-align: top;">
			YYYY
		</td>
		<td style="border: none;">
			four-digit year
		</td>
	</tr>
	<tr style="border: none; background-color: transparent;">
		<td style="border: none; vertical-align: top;">
			MM
		</td>
		<td style="border: none;">
			two-digit month (01=January, etc.)
		</td>
	</tr>
	<tr style="border: none; background-color: transparent;">
		<td style="border: none; vertical-align: top;">
			DD
		</td>
		<td style="border: none;">
			two-digit day of month (01 through 31)
		</td>
	</tr>
	<tr style="border: none; background-color: transparent;">
		<td style="border: none; vertical-align: top;">
			hh
		</td>
		<td style="border: none;">
			two-digit hour of day (00 through 23)
		</td>
	</tr>
	<tr style="border: none; background-color: transparent;">
		<td style="border: none; vertical-align: top;">
			mm
		</td>
		<td style="border: none;">
			two-digit minutes (00 through 59)
		</td>
	</tr>
	<tr style="border: none; background-color: transparent;">
		<td style="border: none; vertical-align: top;">
			ss
		</td>
		<td style="border: none;">
			two-digit seconds (00 through 59)
		</td>
	</tr>
	<tr style="border: none; background-color: transparent;">
		<td style="border: none; vertical-align: top;">
			TZ
		</td>
		<td style="border: none;">
			a timezone specification, either Z for UTC (Universal Time Coordinated) or SHH:MM to represent the timezone offset, where:
			<table>
				<tr style="border: none; background-color: transparent;">
					<td style="border: none; vertical-align: top;">
						S
					</td>
					<td style="border: none;">
						the sign of the offset (+ to mean east of Greenwich or - to mean west)
					</td>
				</tr>
				<tr style="border: none; background-color: transparent;">
					<td style="border: none; vertical-align: top;">
						HH
					</td>
					<td style="border: none;">
						the number of hours offset from Greenwich (00 to 12)
					</td>
				</tr>
				<tr style="border: none; background-color: transparent;">
					<td style="border: none; vertical-align: top;">
						MM
					</td>
					<td style="border: none;">
						the number of additional minutes of offset (typically 00, 15 or 30) T, Z, dash, colon, + and - are literal characters
					</td>
				</tr>
			</table>
		</td>
	</tr>
</table>

## Metadata Expression Language

The REST API's advanced search functionality depends upon having a way to express complex queries on arbitrary collections. In response, we have created a query language having a strong resemblance to SQL, but with additional primitives for date/time constants and geometries.

### String Literals

String literals are written in single quotes, obeying Java escaping rules such that \' is a literal single quote character, \n is a newline, \uNNNN is a Unicode escape and \xNN is a one-byte hexadecimal escape.

### Numeric Literals

Numbers are expressed in the typical fashion. The following are all valid numeric literals:

- 1234

- 0.9987

- 1.2e-4

- 5e3

### Date/Time Literals

Date/time literals are written as in [Date/Time Format](#datetime-format), then surrounded in single quotes and preceded by DT. For example, DT'2013-04-03T11:14:00Z' is a valid date/time literal.

### Time Duration Literals

As with date/time literals, duration literals are also written almost in accordance with ISO8601, then surrounded in single quotes with the leading 'P' moved before the quotes. For example, P'1M2D' is a valid duration literal meaning "one month plus two days before the current time", while P'1DT12.5H' means "one day plus 12.5 hours before the current time".

### Geometry Literals

Geometry literals are expressed directly in a subset of WKT (Well-Known Text) format, as per http://en.wikipedia.org/wiki/Well-known_text, without any additional syntactic adornment required. Supported geometry types are Point, LineString and Polygon (all 2D). The coordinate reference for the geometry can optionally be specified by preceding the WKT string with an SRS (Spatial Reference System) name in single quotes. If the SRS is one of the EPSG (European Petroleum Standards Group) ones then "EPSG:" may be omitted.

A buffer around a geometry can be specified as follows: ```BUFFER( 25 'km' AROUND 'EPSG:4326' POINT(-52.5 47.5) )```

### Search Fields

Search fields are directly referenced by their unique identifiers, such as SATELLITE_INVENTORY.CAPTURE_ST. If a space or other special character is contained in a search field, then the whole field identifier can be surrounded in double quote characters. Furthermore, search field identifiers in double quotes obey Java escaping conventions like regular string literals, so theoretically any character can appear in a search field identifier (though in practice this is unlikely to occur).

### Comparisons and Expressions

Comparisons are written as:

	searchField operator literal

where the set of valid operators depends on the type of literal. No type checking is performed to ensure that the search field matches the operator and literal until the search is actually executed.

Expressions are comprised of the following:

- Comparisons

- Parenthesized expressions

- Negated expressions, i.e., NOT expression

- Expressions combined with AND or OR

Expressions containing both AND and OR obey the usual precedence rules, that is, the expression X OR Y AND Z is implicitly parenthesized as X OR (Y AND Z).

### Operators

The numeric and timestamp operators are the typical ones from SQL: =, <>, <, <=, >, and >=.

The string operators are LIKE, STARTS WITH, ENDS WITH, CONTAINS, and the six numeric operators.

The valid time duration operators are <, <=, >, and >=, with the interpretation being relative to (before) the time the query is executed.

The geometry operators are:

| Operator      | Description                                                                                                                 |
|---------------|-----------------------------------------------------------------------------------------------------------------------------|
| CONTAINS      | Determines if an image geometry is fully within a specified geometry.                                                       |
| CONTAINED BY  | Determines if an image geometry is fully within a specified geometry.                                                       |
| CROSSES       | Determines if an image geometry crosses a specified geometry.                                                               |
| DISJOINT WITH | Determines if an image geometry does not intersect or touch a specified geometry.                                           |
| INTERSECTS    | Determines if an image geometry intersects or touches a specific point of a specified geometry.                             |
| OVERLAPS      | Determines if an image geometry shares space with a specified geometry but is not completely contained within the geometry. |
| TOUCHES       | Determines if an image geometry touches at a single point or along a boundary of a specified geometry.                      |
| WITHIN        | Determines if an image geometry is fully within a specified geometry.                                                       |

The geometry operators are the same as [PostgreSQL spatial relationships](http://postgis.net/workshops/postgis-intro/spatial_relationships.html).

Additionally, the BETWEEN clause from traditional SQL may be used with numeric and timestamp operands, and the IN clause may be used with numeric operands.

### Wildcards

| Symbol | Description                        | Example                                  |
|--------|------------------------------------|------------------------------------------|
| %      | Represents zero or more characters | ```ha%``` finds ha, has, had, have, etc. |
| _      | Represents a single character      | ```s_t``` finds sat and sit              |

### Expression Language Examples

See [Examples Section](#rapi-examples) for practical RAPI examples using the Expression Language.

### Order Statuses

Below is a list of possible Order Statuses (although each collection can have its own statuses):

| Order Status           | Description |
|------------------------|-------------|
| ACQUIRED               | The staged item has been acquired from the order queue for processing by DeliverD. |
| AVAILABLE_FOR_DOWNLOAD | The item is available and ready to be downloaded. For each ordered product, a link appears below the Order Status, allowing you to download the product. |
| AWAITING_PROCESSING    | The item is waiting for some external event to occur before it can continue processing. For example, a digital NAPL order item will stay in this state until the requested product has been digitized and ingested in EODMS. |
| CONVERTED              | Product conversions have been completed successfully. |
| CONVERTING             | DeliverD is performing product conversions (e.g., clipping, format conversion, etc), if necessary. |
| DELIVERED              | The product has been successfully delivered to the user-specified location. |
| DELIVERING             | DeliverD is delivering the converted and packaged product to the specified destination (e.g., DDS, FTP, etc). |
| MEDIA_ORDER_PREPARED   | The NAPL order item has been prepared for physical delivery. |
| MEDIA_ORDER_PROCESSING | The NAPL order item is being submitted for processing (i.e., an e-mail is currently being sent to the NAPL order desk). |
| MEDIA_ORDER_SUBMITTED  | The NAPL order item has been successfully submitted for processing (i.e., an e-mail has been sent to the NAPL order desk). |
| PACKAGED               | Product packaging has been completed successfully. |
| PACKAGING              | DeliverD is performing product packaging (e.g., encrypted zipping, TAR'ing, etc), if necessary. |
| PENDING                | EODMS has successfully received notification of payment for the NAPL order and can continue the order process. |
| PROCESSING             | The item is currently being processed by WES Order. For non-physical orders, this status encompasses the process of retrieving the product from WES Archive. |
| STAGED                 | The product has been successfully retrieved from WES Archive (if necessary), and is awaiting the next available DeliverD process. |
| SUBMITTED              | The item has been submitted to the WES Order queue. |

# RAPI Examples

## Query Examples

### Example 1 - First 20 RCM Images

Get the first 20 records in the RCMImageProducts collection in JSON format:

<table>
	<tr>
		<td rowspan="2"><b>Parameters:</b></td>
		<td>
			<code>collection=RCMImageProducts</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>format=json</code>
		</td>
	</tr>
	<tr>
		<td><b>URL:</b></td>
		<td>
			GET 
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&format=json">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&format=json
			</a>
		</td>
	</tr>
</table>
	
### Example 2 - Air Photo

Retrieves the information for air photos intersecting a specific polygon:
	
<table>
	<tr>
		<td rowspan="2"><b>Parameters:</b></td>
		<td>
			<code>collection=NAPL</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>query=CATALOG_IMAGE.THE_GEOM_4326 INTERSECTS POLYGON ((-75 45,-75 46,-76 46,-76 45,-75 45))</code>
		</td>
	</tr>
	<tr>
		<td><b>URL:</b></td>
		<td>
			GET 
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=NAPL&query=CATALOG_IMAGE.THE_GEOM_4326+INTERSECTS+POLYGON+%28%28-75+45%2C-75+46%2C-76+46%2C-76+45%2C-75+45%29%29">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=NAPL&query=CATALOG_IMAGE.THE_GEOM_4326+INTERSECTS+POLYGON+%28%28-75+45%2C-75+46%2C-76+46%2C-76+45%2C-75+45%29%29
			</a>
		</td>
	</tr>
</table>
	
### Example 3 - RCM Images within Dates

Search for a set of RCM images that were acquired in a date range:
	
<table>
	<tr>
		<td rowspan="3"><b>Parameters:</b></td>
		<td>
			<code>collection=RCMImageProducts</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>query=CATALOG_IMAGE.CREATION_DATE between DT'2020-10-13T00:00:00Z' and DT'2020-10-14T23:59:59Z'</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>format=json</code>
		</td>
	</tr>
	<tr>
		<td><b>URL:</b></td>
		<td>
			GET 
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=CATALOG_IMAGE.CREATION_DATE%20between%20DT%272020-10-13T00%3A00%3A00Z%27%20and%20DT%272020-10-14T23%3A59%3A59Z%27&format=json">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=CATALOG_IMAGE.CREATION_DATE%20between%20DT%272020-10-13T00%3A00%3A00Z%27%20and%20DT%272020-10-14T23%3A59%3A59Z%27&format=json
			</a>
		</td>
	</tr>
</table>

### Example 4 - RCM Images Intersecting AOI

Search for a set of RCM images that intersect an AOI and within a given date range:

<table>
	<tr>
		<td rowspan="3"><b>Parameters:</b></td>
		<td>
			<code>collection=RCMImageProducts</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>query=CATALOG_IMAGE.THE_GEOM_4326 INTERSECTS POLYGON ((-75 45,-75 46,-76 46,-76 45,-75 45)) and CATALOG_IMAGE.CREATION_DATE between DT'2020-10-13T00:00:00Z' and DT'2020-10-14T23:59:59Z'</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>format=json</code>
		</td>
	</tr>
	<tr>
		<td><b>URL:</b></td>
		<td>
			GET 
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=CATALOG_IMAGE.THE_GEOM_4326%20INTERSECTS%20POLYGON%20%28%28-75%2045%2C-75%2046%2C-76%2046%2C-76%2045%2C-75%2045%29%29%20and%20CATALOG_IMAGE.CREATION_DATE%20between%20DT%272020-10-13T00%3A00%3A00Z%27%20and%20DT%272020-10-14T23%3A59%3A59Z%27&format=json">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=CATALOG_IMAGE.THE_GEOM_4326%20INTERSECTS%20POLYGON%20%28%28-75%2045%2C-75%2046%2C-76%2046%2C-76%2045%2C-75%2045%29%29%20and%20CATALOG_IMAGE.CREATION_DATE%20between%20DT%272020-10-13T00%3A00%3A00Z%27%20and%20DT%272020-10-14T23%3A59%3A59Z%27&format=json
			</a>
		</td>
	</tr>
</table>

### Example 5 - Hit Count

Get the total number of images (hit count only) that intersect the AOI in the previous example (but without the date range):

<table>
	<tr>
		<td rowspan="4"><b>Parameters:</b></td>
		<td>
			<code>collection=RCMImageProducts</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>query=CATALOG_IMAGE.THE_GEOM_4326 INTERSECTS POLYGON ((-75 45,-75 46,-76 46,-76 45,-75 45))</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>format=json</code>
		</td>
	</tr>
        <tr>
		<td>
			<code>hitCount=true</code>
		</td>
	</tr>
	<tr>
		<td><b>URL:</b></td>
		<td>
			GET 
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=CATALOG_IMAGE.THE_GEOM_4326%20INTERSECTS%20POLYGON%20%28%28-75%2045%2C-75%2046%2C-76%2046%2C-76%2045%2C-75%2045%29%29&format=json&hitCount=true">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=CATALOG_IMAGE.THE_GEOM_4326%20INTERSECTS%20POLYGON%20%28%28-75%2045%2C-75%2046%2C-76%2046%2C-76%2045%2C-75%2045%29%29&format=json&hitCount=true
			</a>
		</td>
	</tr>
        <tr>
                <td><b>Results:</b></td>
                <td><pre><code>{
    "totalResults": 0,
    "hitCount": 3463,
    "moreResults": false,
    "results": []
}</code></pre></td>
        </tr>
</table>

### Example 6 - Radarsat-1 Images Intersecting AOI

Search for a set of Radarsat-1 images with geometry field that intersects an AOI with a given date range:

<table>
	<tr>
		<td rowspan="4"><b>Parameters:</b></td>
		<td>
			<code>collection=Radarsat1</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>query=CATALOG_IMAGE.THE_GEOM_4326 INTERSECTS POLYGON ((-75 45,-75 46,-76 46,-76 45,-75 45)) and CATALOG_IMAGE.CREATION_DATE between DT'2020-10-13T00:00:00Z' and DT'2020-10-14T23:59:59Z'</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>resultField=CATALOG_IMAGE.THE_GEOM_4326</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>format=json</code>
		</td>
	</tr>
	<tr>
		<td><b>URL:</b></td>
		<td>
			GET 
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=Radarsat1&query=CATALOG_IMAGE.THE_GEOM_4326%20INTERSECTS%20POLYGON%20%28%28-75%2045%2C-75%2046%2C-76%2046%2C-76%2045%2C-75%2045%29%29%20and%20CATALOG_IMAGE.CREATION_DATE%20between%20DT%272020-10-13T00%3A00%3A00Z%27%20and%20DT%272020-10-14T23%3A59%3A59Z%27&format=json&resultField=CATALOG_IMAGE.THE_GEOM_4326">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=Radarsat1&query=CATALOG_IMAGE.THE_GEOM_4326%20INTERSECTS%20POLYGON%20%28%28-75%2045%2C-75%2046%2C-76%2046%2C-76%2045%2C-75%2045%29%29%20and%20CATALOG_IMAGE.CREATION_DATE%20between%20DT%272020-10-13T00%3A00%3A00Z%27%20and%20DT%272020-10-14T23%3A59%3A59Z%27&format=json&resultField=CATALOG_IMAGE.THE_GEOM_4326
			</a>
		</td>
	</tr>
</table>

### Example 7 - RCM Images with Specific Incidence Angles

Search for images with a given incidence angle range:

<table>
	<tr>
		<td rowspan="3"><b>Parameters:</b></td>
		<td>
			<code>collection=RCMImageProducts</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>query=(SENSOR_BEAM_CONFIG.INCIDENCE_LOW >= 10.0 AND SENSOR_BEAM_CONFIG.INCIDENCE_LOW < 20.0) OR (SENSOR_BEAM_CONFIG.INCIDENCE_HIGH >= 10.0 AND SENSOR_BEAM_CONFIG.INCIDENCE_HIGH < 20.0)</code>
		</td>
	</tr>
	<tr>
		<td>
			<code>format=json</code>
		</td>
	</tr>
	<tr>
		<td><b>URL:</b></td>
		<td>
			GET 
			<a href="https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=(SENSOR_BEAM_CONFIG.INCIDENCE_LOW%20%3E%3D%2010.0%20AND%20SENSOR_BEAM_CONFIG.INCIDENCE_LOW%20%3C%2020.0)%20OR%20(SENSOR_BEAM_CONFIG.INCIDENCE_HIGH%20%3E%3D%2010.0%20AND%20SENSOR_BEAM_CONFIG.INCIDENCE_HIGH%20%3C%2020.0)">
				https://www.eodms-sgdot.nrcan-rncan.gc.ca/wes/rapi/search?collection=RCMImageProducts&query=(SENSOR_BEAM_CONFIG.INCIDENCE_LOW%20%3E%3D%2010.0%20AND%20SENSOR_BEAM_CONFIG.INCIDENCE_LOW%20%3C%2020.0)%20OR%20(SENSOR_BEAM_CONFIG.INCIDENCE_HIGH%20%3E%3D%2010.0%20AND%20SENSOR_BEAM_CONFIG.INCIDENCE_HIGH%20%3C%2020.0)
			</a>
		</td>
	</tr>
</table>