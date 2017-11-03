# FACT - REST API

:no_entry_sign: **Caution**: The API is subject to change. This document is updated regularly but differences might still exist.

:no_entry_sign: **Caution**: All data must be sent to the server as `application/json`.  

:no_entry_sign: **Caution**: Binary data must be *base64* encoded.

## Index
1. [Firmware](#restfirmwareuid)
2. [FileObject](#restfile_objectuid)
3. [Compare](#restcomparecompare_id)
4. [Binary](#restbinaryuid)

In accordance to best practices in HTTP API design, the **FACT** REST API has recently been changed to be more streamlined, partly by reducing the number of endpoints to four: _/firmware_, _/file\_objects_, _/binary_ and _/compare_.
The _firmware_ and _file\_object_ endpoints support a common set of parameters: _query_, _offset_ and _limit_.
* _query_ offers a way of subsetting the requested resources, analogous to the Web-UIs advanced search.
* _offset_ and _limit_ can be used for paging. ?skip=100&limit=10 will give results 101 to 110 for the given request.

## /rest/firmware[/\<uid\>]
Upload a firmware and query the firmware database.

### PUT

Post without further parameters. The HTTP body shall contain a json document of the following structure:

```python
{
  "device_name": <string>,
  "device_class": <string>,
  "file_name": <string>,
  "firmware_version": <string>,
  "vendor": <string>,
  "release_date": <string>,
  "requested_analysis_systems": <list>,
  "binary": <string(base64)>
}
```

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
curl http://localhost:5000/rest/firmware -X PUT -H "Content-Type: application/json" -d '{"vendor": "AVM", "device_class": "Router", "file_name": "rest_test.txt", "requested_analysis_systems": ["file_type", "file_hashes"], "binary": "dGVzdDEyMzQgdGhpcyBpcyBzb21lIHRlc3QgZmlsZQ==", "device_name": "rest_test", "firmware_version": "1", "release_date": "2011-01-01"}'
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

For possible responses see the /firmware enpoint. The only difference is that the _firmware_ field in the single response is called _file\_object_ instead.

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

### POST

```python
{
    "uid":  <string>
}
```
**Response:** json  (Example)
```python
{
    "unpacker": {
        "number_of_unpacked_files": 1,
        "plugin_used": "PaTool"
    },
    "file_hashes": {
        "whirlpool":  [...],
        "sha512": [...],
        "md5": "b9b55caff52e4eea0b26cf059b362791",
        "sha256": "5e0846c46ecd072e976da50a57727552c7db15daa68f280bb8e2e28b096e6939",
        "sha1": "0a5828498090058bb65622d349957d2339815c66",
        "ssdeep": "98304:B0zqN0VQuHlEuEQFvYDGDIGwWySi+H4OgfRjTwV5vloknUTx:HN0VQ+Rvp0JBaoRitnUl",
        "ripemd160": "9cbbd8876738646dafa6694dc574c9236c9ebf18"
    },
    "file_type": {
        "full": "Zip archive data, at least v2.0 to extract",
        "mime": "application/zip"
    }
}
```  
:no_entry_sign: **Caution**: Result does not include summaries! If you need summaries, use "Extended Analysis Result Download".
  
**Curl Sample:**
```bash
curl http://localhost:5000/rest/analysis -X GET -H "Content-Type: application/json" -d '{"uid": "ceb0b13da1e765ec105460cf68367b78ed78b99fcbdd7654999a07b5b87e8f16_31"}'
```