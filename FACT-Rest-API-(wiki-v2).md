# FACT - REST API

:no_entry_sign: **Caution**: The API is subject to change. This document is updated regularly but differences might still exist.

:no_entry_sign: **Caution**: All data must be sent to the server as `application/json`.  

:no_entry_sign: **Caution**: Binary data must be *base64* encoded.

## Index
1. [Firmware](#restfirmwareuid)
2. [FileObject](#restfile_objectuid)
3. [Compare](#restcomparecompare_id)
4. [Binary](#restbinaryuid)
6. [Binary Search](#restbinary_searchsearch_id)
7. [System Status](#reststatus)
8. [Authentication](#authentication)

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

 Parameter | Effect | data format | example
---------- | ------ | ----------- | --------
 update | update firmware | json list containing plug in names as string | `update=["cpu_architecture"]`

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

 Parameter | Effect | data format | example
---------- | ------ | ----------- | --------
 summary | include summary in result | boolean [true, false] | `summary=true`
 offset | offset of results (paging) | integer (0 to ignore) | `offset=10`
 limit | number of results (paging) | integer (0 to ignore) | `limit=5`
 query | MongoDB style query (see advanced search) | json document | `{"device_class": "Router"}`
 recursive | Requires query. Query for parent firmware of matching objects | boolean [true, false] | `recursive=true`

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
