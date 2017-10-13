# FACT - REST API

:no_entry_sign: **Caution**: All data must be sent to the server as `application/json`.  
:no_entry_sign: **Caution**: Binary data must be *base64* encoded.

## Index
1. [Upload](#1-upload)
2. [Download](#2-download)
3. [Analysis](#3-analysis)
4. [Compare](#4-compare)
5. [Search](#5-search)

## 1. Upload
Upload a firmware.  

**URL:** /rest/upload  
**Method:** PUT  
**Request:** json 

```python
{
  'device_name': <string>,
  'device_class': <string>,
  'file_name': <string>,
  'firmware_version': <string>,
  'vendor': <string>,
  'release_date': <string>,
  'requested_analysis_systems': <list>,
  'binary': <string(base64)>
}
```

**Response:** json

```python
{
    'status': 1,    # status: 0 = success;  1 = error
    'uid': None     # unique identifier of the uploaded firmware or None if an error occured
    'error': "file_name not found"  # error message (only present if an error occurred)
}
```
**Curl Sample:**
```bash
curl http://localhost:5000/rest/upload  -X PUT -H "Content-Type: application/json" -d '{"vendor": "AVM", "device_class": "Router", "file_name": "rest_test.txt", "requested_analysis_systems": ["file_type", "file_hashes"], "binary": "dGVzdDEyMzQgdGhpcyBpcyBzb21lIHRlc3QgZmlsZQ==", "device_name": "rest_test", "firmware_version": "1", "release_date": "2011-01-01"}'
```

## 2. Download

### RAW File Download
**URL:** /rest/download   
**Method:** GET  
**Request:** json  
```python
{
    "uid":  <string>
}
```
**Response:** json  
```python
{
    "binary": <string(base64)>,
    "file_name": <string>,
    "SHA256": <string>
}
```  
**Curl Sample:**
```bash
curl http://localhost:5000/rest/download -X GET -H "Content-Type: application/json" -d '{"uid": "ceb0b13da1e765ec105460cf68367b78ed78b99fcbdd7654999a07b5b87e8f16_31"}'
```

## 3. Analysis

### Analysis Result Download
**URL:** /rest/analysis  
**Method:** GET  
**Request:** json  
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

### Extended Analysis Result Download
Equal to "Analysis Result Download" but includes file meta and summaries.  
**URL:** /rest/extended_analysis  

## 4. Compare

### Request Compare
**URL:** /rest/compare  
**Method:** PUT  
**Request:** json  
```python
{
    "uid_list":  <list>,
    "redo":  <Boolean>  # optional; if set to 'True' the comparison is executed, irrespective of whether the files were already compared
}
```
**Response:** json  
```python
{
   'status':  <Integer>,  # status: 0 = success; 1 = error
   'message':  <String>   # error message on error
}
```  
**Curl Sample:**
```bash
curl http://localhost:5000/rest/compare -X PUT -H "Content-Type: application/json" -d '{"uid_list": ["2d63c2bcc2a9e1618c79310fdd2b77a83600a499f77c809a535e045aa499b169_42659840", ...], "redo": false}'
```

### Compare Result Download
**URL:** /rest/compare  
**Method:** GET  
**Request:** json  
```python
{
    "uid_list":  <list>,
}
```
**Response:** json  
```python
{
    "general": {
        "version": <dict with uid as keys and version as values>,
        "virtual_file_path": <dict with uid as keys and virtual file path list as values>,
        "hid": <dict>,  # keys: uids, values: hids,
        "device_name": <dict>,  # keys: uids, values: device names
        "release_date": <dict>,  # keys: uids, values: release dates (strings "YYYY-MM-DD")
        "device_class": <dict>,  # keys: uids, values: device name classes
        "number_of_files": <dict>,  # keys: uids, values: number of included files (int)
        "size": <dict>,  # keys: uids, values: file size in bytes
        "vendor": <dict>  # keys: uids, values: vendor names
    },
    "_id": <string>,  # the id is a string composed of the sorted uids split by semicolons
    "plugins": <dict with plugins as keys and results/options as values>
}
```  
Response is http-code 400 or 404 on error.  
**Curl Sample:**
```bash
curl http://localhost:5000/rest/compare -X GET -H "Content-Type: application/json" -d '{"uid_list": ["2d63c2bcc2a9e1618c79310fdd2b77a83600a499f77c809a535e045aa499b169_42659840", ...], "redo": false}'
```

## 5. Search
**URL:** /rest/search   
**Method:** GET  
**Request:** url
```python
search_query=<query>  # Mongo compatible search string. Needs to be URLencoded (cf. urllib.parse.quote).
firmware_flag=<true/false> # Optional. If set to true, the firmware's uid including the file matching the search string will be returned.
```
**Response:** json  
```python
{
    "uids":  <list of uid strings>
}
```  
**Curl Sample:**
```bash
curl 'http://localhost:5000/rest/search?search_query=%7B%22device_class%22%3A%20%22Router%22%7D&firmware_flag=false'
```
