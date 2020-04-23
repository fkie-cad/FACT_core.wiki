# FACT - rest API

The FACT rest API intends to offer close to 100 % functionality of FACT in a script-able and integrate-able interface. The API does not comply with all REST guidelines perfectly, but aims to allow understandable and efficient interfacing.

All data send as message body and all data received from the API is of `application/json` format. This allows easy integration into most programming languages, most commonly *javascript* and *python*. Since **json** does not support binary data, all binary data is additionally encoded in **base64**. 

The API offers a number of URL parameters to go with GET requests. The parameters for each endpoint are listed via tables at the beginning of the endpoint descriptions below. They come with a usage example, but there will be a handful of usage examples listed after the introduction. Aside from the URL parameters the following descriptions provide information on each endpoint regarding:

- What it's for
- How to use it
- What the response looks like

Note :warning: that the API is not versioned and thus subject to change. We try to issue timely deprecation warnings before a field or endpoint is to be removed.

## General example

[![asciicast](https://asciinema.org/a/qQI2l1HgJADKHohQJ4qwtPfZV.svg)](https://asciinema.org/a/qQI2l1HgJADKHohQJ4qwtPfZV)

## Endpoints
1. [Firmware](#restfirmwareuid)
2. [FileObject](#restfile_objectuid)
3. [Compare](#restcomparecompare_id)
4. [Binary](#restbinaryuid)
6. [Binary Search](#restbinary_searchsearch_id)
7. [System Status](#reststatus)
8. [Missing Analyses](#restmissing)
9. [Authentication](#authentication)

In accordance to best practices in HTTP API design, the **FACT** REST API has recently been changed to be more streamlined, partly by reducing the number of endpoints to four: _/firmware_, _/file\_objects_, _/binary_ and _/compare_.
The _firmware_ and _file\_object_ endpoints support a common set of parameters: _query_, _offset_ and _limit_.
* _query_ offers a way of subsetting the requested resources, analogous to the Web-UIs advanced search.
* _offset_ and _limit_ can be used for paging. ?skip=100&limit=10 will give results 101 to 110 for the given request.

## /rest/firmware[/\<uid\>]
Upload a firmware and query the firmware database.

### PUT

❗️ From version 2.5 there is a new field "device_part".  
Post without further parameters. The HTTP body shall contain a json document of the following structure:

```python
{
  "device_name": <string>,
  "device_part": <string>,           # new in FACT 2.5
  "device_class": <string>,
  "file_name": <string>,
  "version": <string>,               # supersedes firmware_version field
  "vendor": <string>,
  "release_date": <string>,
  "tags": <string>,
  "requested_analysis_systems": <list>,
  "binary": <string(base64)>
}
```

The following parameters can be applied for this request:

 Parameter | Effect | Data format | Example
---------- | ------ | ----------- | --------
 update | update firmware | json list containing plug in names | `update=["cpu_architecture"]`

Note again, that the binary has to be a base64 string representing the raw binary you want to submit.
The response, also a json document is of the form:

```python
{
    "uid": <string>,            # new unique identifier for uploaded firmware
    "status": 0,                # 0 for success, 1 for an error
    "request_resource": "/rest/firmware",
    "timestamp": <integer>,     # linux timestamp of request
    "request": <json_document>  # the input document
}
```

in case of an error, the _uid_ will not be present, instead an _error\_message_ will be given. Also the status field will be 1.

**Curl Sample:**
```bash
curl http://localhost:5000/rest/firmware -X PUT -H "Content-Type: application/json" -d '{"vendor": "AVM", "device_class": "Router", "file_name": "rest_test.txt", "requested_analysis_systems": ["file_type", "file_hashes"], "binary": "dGVzdDEyMzQgdGhpcyBpcyBzb21lIHRlc3QgZmlsZQ==", "device_name": "rest_test", "firmware_version": "1", "release_date": "2011-01-01", "tags": "tag1,tag2"}'
```

### GET

Either request a single firmware by supplying the /[uid] parameter in the URL or browse the complete firmware database. For the latter use query, offset and limit to reduce the number of results.

If a single firmware is requested, the result is of the form:

```python
{
    "firmware": <json_document>,  # meta data and analysis results for the requested firmware
    "status": 0,                  # 0 for success, 1 for an error
    "request_resource": "/rest/firmware",
    "timestamp": <integer>,       # linux timestamp of request
    "request": {
        "uid": <string>    # the requested uid
    }
}
```

 Parameter | Effect | Data format | Example
---------- | ------ | ----------- | --------
 summary | include summary in result | boolean [true, false] | `summary=true`
 offset | offset of results (paging) | integer (0 to ignore) | `offset=10`
 limit | number of results (paging) | integer (0 to ignore) | `limit=5`
 query | MongoDB style query (see advanced search) | json document | `{"device_class": "Router"}`
 recursive | Requires query. Query for parent firmware of matching objects | boolean [true, false] | `recursive=true`
 inverted | Requires query and recursive. Query for parent firmware that does not include the matching objects | boolean [true, false] | `inverted=true`

Requests on the complete database are responded similar:

```python
{
    "uids": <list>,               # list of uids for firmwares that match the request
    "status": 0,                  # 0 for success, 1 for an error
    "request_resource": "/rest/firmware",
    "timestamp": <integer>,       # linux timestamp of request
    "request": {
        "offset": <integer>,      # 0 if not used  
        "limit": <integer>,       # 0 if not used
        "query": <json_document>  # empty if not used 
    }
}
```

In case of an error, the _uids_ or _firmware_ field respectively will be replaced again by an _error\_message_ field.
To get a full summary of the analyses when requesting a single firmware, add the URL parameter `summary=true` to your request.

**Curl Sample:** (Multiple Firmware objects)
```bash
curl 'http://localhost:5000/rest/firmware?limit=3&offset=5' -X GET -G --data-urlencode 'query={"device_class": "Router"}'
```

**Curl Sample:** (Single Firmware)
```bash
curl 'http://localhost:5000/rest/firmware/e692eca8505b0f4a3572d4d42940c6d5706b8aabec6ad1914bd4d733be9dfecf_25221120' -X GET
```
## /rest/file\_object[/\<uid\>]

Browse the database file objects or request specific file.

### GET  

The /file\_object endpoint works exactly like the GET part of the /firmware endpoint. It allows requesting a specific FileObject by providing the [uid] parameter in the URL as well as browsing the database by applying _query_, _limit_ and _offset_.

 Parameter | Effect | Data format | Example
---------- | ------ | ----------- | --------
 summary | include summary in result | boolean [true, false] | `summary=true`
 offset | offset of results (paging) | integer (0 to ignore) | `offset=10`
 limit | number of results (paging) | integer (0 to ignore) | `limit=5`
 query | MongoDB style query (see advanced search) | json document | `{"device_class": "Router"}`


For possible responses see the /firmware endpoint. The only difference is that the _firmware_ field in the single response is called _file\_object_ instead.

**Curl Sample:** (Multiple FileObjects)
```bash
curl 'http://localhost:5000/rest/file_object?limit=100' -G --data-urlencode 'query={"size": 512}' -X GET
```

**Curl Sample:** (Single FileObject)
```bash
curl 'http://localhost:5000/rest/file_object/6afa145520c15df916818997fd87202e8472141bb2ecf4869710cb026f15f9f8_28' -X GET
```

## /rest/compare[/\<compare\_id\>]

Issue compares and retrieve compare results.

### PUT

Start the comparison of a given list of uids. The _uid\_list_ shall contain uids of already analysed FileObjects or Firmware objects. The body then contains a json document of the following structure:

```python
{
    "uid_list":  <list>,
    "redo":  <Boolean>     # optional. if 'True' existing comparisons are overwritten
}
```

The response will contain a _status_ field among others. If the status is 1 an _error\_message_ field is added: 

```python
{
    "message": <string>,          # optional. If status == 0, a notice is provided
    "status": 0,                  # 0 for success, 1 for an error
    "request_resource": "/rest/compare",
    "timestamp": <integer>,       # linux timestamp of request
    "request": <json_document>,   # see request format
    "error_message": <string>     # optional. Not present in for status == 0
}
```  

### GET

A compare result can be requested by GET request on the /rest/compare/\<compare_id\> endpoint, by providing a semicolon seperated list of uids as compare\_id (see example below). The reponse will contain a json_document with the compare result, along with the fields _status_, _timestamp_, _request\_resource_ and _request_ as meta data.

**Curl Sample:** (PUT)
```bash
curl http://localhost:5000/rest/compare -X PUT -H "Content-Type: application/json" -d '{"uid_list": ["2d63c2bcc2a9e1618c79310fdd2b77a83600a499f77c809a535e045aa499b169_42659840", ...], "redo": false}'
```

**Curl Sample:** (GET)
```bash
curl 'http://localhost:5000/rest/compare/6a4cba6f73a25f179e4d42460e9383ba499f93e12a9d6d81a7bdf0ea9d936a13_566112;f432dcff65513707659d2d6f3dbd43eefcc580b8c1a48cd3c1ef17a51d71cbb3_564500' -X GET
```


## /rest/binary/\<uid\>

Request the binary of a given Firmware or FileObject.

### GET

Request a binary by providing the uid of the corresponding object in the URL.


 Parameter | Effect | Data format | Example
---------- | ------ | ----------- | --------
 tar | Get tar.gz packed contents of target | boolean [true, false] | `tar=true`

The response contains the binary in base64 encoding as well as the SHA-256 sum of the binary as checksum and the original name of the file:

```python
{  
    "SHA256": <string>,     # SHA-256 checksum of raw binary (not of base64 encoding)
    "binary": <string>,     # base64 representation of the binary
    "file_name": <string>,  # original name of the downloaded file
    "request":{  
        "uid": <string>     # the requested uid
    },
    "request_resource": "/rest/binary",
    "status": 0,            # 0 for success, 1 for an error
    "timestamp": <integer>  # linux timestamp of request
}
```

**Curl Sample:**
```bash
curl http://localhost:5000/rest/binary/ceb0b13da1e765ec105460cf68367b78ed78b99fcbdd7654999a07b5b87e8f16_31 -X GET
```

## /rest/binary_search[/\<search\_id\>]

Start a binary search on the binary database (or optionally on a single firmware) and fetch the results.

### POST

Start a binary search on the binary database by providing a set of YARA rules in the request data.
The request data should have the form:
```python
{
  "rule_file": <string>,  # a string containing the YARA rules
  "uid": <string>         # optional: the firmware UID
}
```
The UID is optional and only needs to be included if the search should be executed on the files of a single firmware.

The response data contains a `search_id` which is used to fetch the search results. 
The POST only initiates the search.
In order to get the search results, please use the GET interface.

#### Curl Sample
```bash
curl 127.0.0.1:5000/rest/binary_search -X POST -d '{"rule_file": "rule rulename {strings: $a = \"OpenSSL\" condition: $a }", "uid": "715947e9e69aefcde3c09fe0b769a7210b0646b542bd8d958e3902eacb661ca7_2551176"}' -H "Content-Type: application/json"
```

### GET

Get the results of a previously initiated binary search.
The `search_id` (provided by the POST request) is needed to fetch the corresponding search result.
The result of the search request can only be fetched once. 
After this, the search needs to be started again.

The results have the form:
```python
{
    'binary_search_results': {
        '<rule_name_1>': ['<matching_uid_1>', ...],
        '<rule_name_2>': [...], 
        ...
    },
    ...
}
```

#### Curl Sample
```bash
curl -X GET 127.0.0.1:5000/rest/binary_search/77479d57ad4c24cc471413147e1eb456915cde22ae07a3c2761d95d1eb5d9545_1533566955.8252065
```

## /rest/status

Request the system status of FACT.

### GET

Request a json document showing the system state of FACT, similar to the system health page of the GUI.

The results have the form:
```python
{
    "status": 0,
    "timestamp": 1585810371
    "request_resource": "/rest/status",
    "plugins": {
        "binwalk": {
            "description": "binwalk signature and entropy analysis",
            "version": "0.5.2"
        },
        [...]
    },
    "system_status": {
        "backend": {
            "_id": "backend",
            "last_update": 1585810370.731242,
            "name": "backend",
            "platform": {
                "fact_version": "3.1-dev",
                "os": "Ubuntu 18.04",
                "python": "3.6.9"
            },
            "status": "online",
            "system": {
                "cpu_cores": 8,
                "disk_percent": 29.8,
                "load_average": "0.4, 0.45, 0.33",
                "memory_percent": 18.0,
                [...]
            },
            "unpacking": {
                "unpacking_queue": 0
            }
            "analysis": {
                "analysis_main_scheduler": 0,
                "plugins": {
                    "binwalk": {
                        "active": 0,
                        "queue": 0
                    },
                    [...]
                }
            },
        },
        "database": {
            "_id": "database",
            [...]
        },
        "frontend": {
            "_id": "frontend",
            [...]
        }
    },
}
```

**Curl Sample:**
```bash
curl http://localhost:5000/rest/status -X GET
```

## /rest/missing

Search the database for missing entries.

### GET

Search for:
- Missing files: Files whose UID is contained in the `files_included` of some object but that are not found in the database
- Missing analyses: File objects that are lacking analyses which were performed on their parent firmware

The results have the form:
```python
{
    "missing_files": {
        "<Parent FW/FO UID>": ["<missing file 1 UID>", ...],
        ...
    },
    "missing_analyses": {
        "<Root FW UID>": ["<file 1 missing analysis UID>", ...],
        ...
    },
    "request_resource": "/rest/missing",
    "status": 0,            # 0 for success, 1 for an error
    "timestamp": <integer>  # linux timestamp of request
}
```

**Curl Sample:**
```bash
curl http://localhost:5000/rest/missing -X GET
```


## Authentication

If the authentication option is enabled in the configuration, each REST request has to be accompanied by an API key in the HTTP header. For more information regarding the authentication in general and which function needs what level of privilege see [FACT authentication](https://github.com/fkie-cad/FACT_core/wiki/Authentication).

If your user has been given the exemplary key `ABCDEFG=` a request to the `/rest/binary` endpoint in accordance to the  example given above would look like:

```bash
curl http://localhost:5000/rest/binary/ceb0b13da1e765ec105460cf68367b78ed78b99fcbdd7654999a07b5b87e8f16_31 -X GET --header 'Authorization: ABCDEFG=' -L
```
