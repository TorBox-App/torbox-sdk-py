# torbox.DownloadsApi

All URIs are relative to *https://api.torbox.app*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_download_list**](DownloadsApi.md#get_download_list) | **GET** /v1/api/downloads/mylist | Get Download List
[**report_download**](DownloadsApi.md#report_download) | **POST** /v1/api/downloads/report | Report Download
[**search_downloads**](DownloadsApi.md#search_downloads) | **GET** /v1/api/downloads/search | Search Downloads


# **get_download_list**
> GetDownloadListResponse get_download_list(bypass_cache=bypass_cache, offset=offset, limit=limit, files=files, active=active, cached=cached, airlocked=airlocked, has_tags=has_tags, tag=tag, tag_match=tag_match, download_state=download_state, progress=progress, download_speed=download_speed, eta=eta, size=size, type=type, torrent_id=torrent_id, usenet_id=usenet_id, webdl_id=webdl_id)

Get Download List

### Overview

Gets the user's torrents, usenet downloads and web downloads in one list, newest first. Each item has the same fields as in the list of its own type (Get Torrent List, Get Usenet List, Get Web Download List), plus `download_type`, which is `torrent`, `usenet` or `webdl`, and minus a few that are left out: `auth_id` and `server` on every item, `long_term_seeding` and `download_path` on torrents, and `download_id` on usenet and web downloads. Unlike those lists, `files` defaults to false here, so items leave out `files` and `expires_at` unless you send `files=true`. Web downloads are spelled `webdl` here, in `download_type` and in the `type` filter.

### Order and paging

Items are sorted by `created_at`, newest first. Items created at the same moment are ordered by type (torrents, then usenet downloads, then web downloads), then by `id`, highest first. Torrents with no `created_at` come last. `offset` and `limit` page through the sorted list, and a response holds at most `limit` items. The list is read live, so it always shows the current state of each download.

### Filtering

Every filter is optional. Several filters combine with AND: an item is returned only when it matches all of them, for example `?type=torrent&type=usenet&cached=true`. `offset` and `limit` then page through the matching items.

- `type` can be repeated, and keeps only those download types.

- `torrent_id`, `usenet_id` and `webdl_id` can each be repeated, and limit the list to the items they name: `?torrent_id=5&torrent_id=9&usenet_id=12` returns at most those three items. Types with no ids given are left out. Ids that don't exist, or that belong to another user, are simply missing from the list. They combine with every other filter, so `?type=usenet&torrent_id=5` returns an empty list.

- `tag` can be repeated (`?tag=favorite&tag=important`). With `tag_match=any`, the default, an item needs at least one of the tags. With `tag_match=all` it needs every one of them. Tags are compared ignoring case.

- `download_state` can be repeated, and matches the whole state exactly, ignoring case. Give the full text, for example `failed (uploading)`: `failed` alone does not match it. The states differ by type; see the list endpoint of each type for its common states.

- The number filters (`progress`, `download_speed`, `eta` and `size`) take `op:number` values, where `op` is `gt` (greater than), `gte` (at least), `lt` (less than), `lte` (at most) or `eq` (equal to). Repeat a filter to combine comparisons: `?eta=gte:60&eta=lt:3600` returns items with an ETA of at least one minute and under one hour. Every comparison must hold. `progress` accepts decimals (`progress=gte:0.5`); the other filters take whole numbers. An item with no value for the field never matches. `eq` compares decimals exactly, so on `progress` it is meant for `eq:0` and `eq:1`.

- Bounds that contradict each other, such as `progress=gt:0.9&progress=lt:0.1`, return an empty list.

- Torrent-only filters (`private`, `seed`, `has_magnet`, `seeds`, `peers`, `upload_speed`, `ratio`) are not available here and are ignored. Use Get Torrent List for them.

- A value of the wrong type, such as `size=gt:abc`, `size=100` (no operator), `size=gt:1.5` (a decimal for a whole-number field), `type=webdownload` or `tag_match=some`, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.

### Authorization

Requires an API key using the Authorization Bearer Header.


### Example

* Bearer Authentication (ApiKey):

```python
import torbox
from torbox.models.get_download_list_response import GetDownloadListResponse
from torbox.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.torbox.app
# See configuration.py for a list of all supported configuration parameters.
configuration = torbox.Configuration(
    host = "https://api.torbox.app"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: ApiKey
configuration = torbox.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with torbox.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = torbox.DownloadsApi(api_client)
    bypass_cache = False # bool | Accept cached data only if it is at most 3 seconds old. (optional) (default to False)
    offset = 0 # int | Determines how many matching items to skip. Default is 0. Optional. (optional) (default to 0)
    limit = 1000 # int | Determines the number of items to recieve per request. Default is 1000. Optional. (optional) (default to 1000)
    files = False # bool | Include each item's `files` and `expires_at`. Default is false, so the list leaves them out unless you set `files=true`. Optional. (optional) (default to False)
    active = True # bool | Shows only active (true) or only inactive (false) downloads. Optional. (optional)
    cached = True # bool | Shows only cached (true) or only uncached (false) downloads. Optional. (optional)
    airlocked = True # bool | Shows only airlocked (true) or only not airlocked (false) downloads. Optional. (optional)
    has_tags = True # bool | Shows only downloads with at least one tag (true), or with no tags (false). Optional. (optional)
    tag = ['tag_example'] # List[str] | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. (optional)
    tag_match = 'any' # str | How several tags match. `any` (the default) needs one of them, `all` needs every one. Optional. (optional) (default to 'any')
    download_state = ['download_state_example'] # List[str] | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. (optional)
    progress = ['progress_example'] # List[str] | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is `op:number`. Repeat it to combine comparisons, for example `progress=gte:0.5&progress=lt:1`. Optional. (optional)
    download_speed = ['download_speed_example'] # List[str] | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. (optional)
    eta = ['eta_example'] # List[str] | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons, for example `eta=gte:60&eta=lt:3600`. Optional. (optional)
    size = ['size_example'] # List[str] | Shows only downloads whose size, in bytes, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. (optional)
    type = ['type_example'] # List[str] | Shows only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. (optional)
    torrent_id = [56] # List[int] | Shows only the torrents with these ids. Repeat it for several ids. Optional. (optional)
    usenet_id = [56] # List[int] | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. (optional)
    webdl_id = [56] # List[int] | Shows only the web downloads with these ids. Repeat it for several ids. Optional. (optional)

    try:
        # Get Download List
        api_response = api_instance.get_download_list(bypass_cache=bypass_cache, offset=offset, limit=limit, files=files, active=active, cached=cached, airlocked=airlocked, has_tags=has_tags, tag=tag, tag_match=tag_match, download_state=download_state, progress=progress, download_speed=download_speed, eta=eta, size=size, type=type, torrent_id=torrent_id, usenet_id=usenet_id, webdl_id=webdl_id)
        print("The response of DownloadsApi->get_download_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DownloadsApi->get_download_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bypass_cache** | **bool**| Accept cached data only if it is at most 3 seconds old. | [optional] [default to False]
 **offset** | **int**| Determines how many matching items to skip. Default is 0. Optional. | [optional] [default to 0]
 **limit** | **int**| Determines the number of items to recieve per request. Default is 1000. Optional. | [optional] [default to 1000]
 **files** | **bool**| Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the list leaves them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [optional] [default to False]
 **active** | **bool**| Shows only active (true) or only inactive (false) downloads. Optional. | [optional] 
 **cached** | **bool**| Shows only cached (true) or only uncached (false) downloads. Optional. | [optional] 
 **airlocked** | **bool**| Shows only airlocked (true) or only not airlocked (false) downloads. Optional. | [optional] 
 **has_tags** | **bool**| Shows only downloads with at least one tag (true), or with no tags (false). Optional. | [optional] 
 **tag** | [**List[str]**](str.md)| Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. | [optional] 
 **tag_match** | **str**| How several tags match. &#x60;any&#x60; (the default) needs one of them, &#x60;all&#x60; needs every one. Optional. | [optional] [default to &#39;any&#39;]
 **download_state** | [**List[str]**](str.md)| Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. | [optional] 
 **progress** | [**List[str]**](str.md)| Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is &#x60;op:number&#x60;. Repeat it to combine comparisons, for example &#x60;progress&#x3D;gte:0.5&amp;progress&#x3D;lt:1&#x60;. Optional. | [optional] 
 **download_speed** | [**List[str]**](str.md)| Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [optional] 
 **eta** | [**List[str]**](str.md)| Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons, for example &#x60;eta&#x3D;gte:60&amp;eta&#x3D;lt:3600&#x60;. Optional. | [optional] 
 **size** | [**List[str]**](str.md)| Shows only downloads whose size, in bytes, passes every comparison given. Each value is &#x60;op:number&#x60;, with a whole number. Repeat it to combine comparisons. Optional. | [optional] 
 **type** | [**List[str]**](str.md)| Shows only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [optional] 
 **torrent_id** | [**List[int]**](int.md)| Shows only the torrents with these ids. Repeat it for several ids. Optional. | [optional] 
 **usenet_id** | [**List[int]**](int.md)| Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. | [optional] 
 **webdl_id** | [**List[int]**](int.md)| Shows only the web downloads with these ids. Repeat it for several ids. Optional. | [optional] 

### Return type

[**GetDownloadListResponse**](GetDownloadListResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Validation Error |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **report_download**
> ReportDownloadResponse report_download(download_report_query)

Report Download

### Overview

Reports one of the user's downloads to the TorBox Safety team, for example because it contains malware, is missing files or does not work. The download is named by its `id` and `type`, and must belong to the user: an ID that does not exist, or that belongs to another user, returns a 404 `ITEM_NOT_FOUND`.

A user can have one open report per download. While an earlier report of the same download by the same user is still pending, another report returns a 409 `DUPLICATE_ITEM` and nothing is saved, whatever its reason. Once the TorBox Safety team has approved or rejected that report, the download can be reported again.

### Reasons

`reason` must be one of:

- `not_working`

- `malware`

- `copyright`

- `slow_download`

- `illicit_content`

- `missing_files`

`reason` and `type` ignore case. Any other value, or a `comment` longer than 500 characters, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.

### Authorization

Requires an API key using the Authorization Bearer Header.


### Example

* Bearer Authentication (ApiKey):

```python
import torbox
from torbox.models.download_report_query import DownloadReportQuery
from torbox.models.report_download_response import ReportDownloadResponse
from torbox.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.torbox.app
# See configuration.py for a list of all supported configuration parameters.
configuration = torbox.Configuration(
    host = "https://api.torbox.app"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: ApiKey
configuration = torbox.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with torbox.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = torbox.DownloadsApi(api_client)
    download_report_query = {"id":812,"type":"torrent","reason":"malware","comment":"The archive holds an .exe file that my antivirus flags."} # DownloadReportQuery | 

    try:
        # Report Download
        api_response = api_instance.report_download(download_report_query)
        print("The response of DownloadsApi->report_download:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DownloadsApi->report_download: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **download_report_query** | [**DownloadReportQuery**](DownloadReportQuery.md)|  | 

### Return type

[**ReportDownloadResponse**](ReportDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Validation Error |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **search_downloads**
> SearchDownloadsResponse search_downloads(query, offset=offset, limit=limit, files=files, type=type, cached=cached, tag=tag)

Search Downloads

### Overview

Searches the user's torrents, usenet downloads and web downloads by name and by file name, and returns the matches newest first. The items have the same fields and the same order as in Get Download List: each has `download_type` (`torrent`, `usenet` or `webdl`), and `files` defaults to false, so items leave out `files` and `expires_at` unless you send `files=true`. Nothing is cached, so results always show the current state of each download.

### How the query matches

- `query` is split into words on whitespace. Every word must appear, in any order, and case is ignored.

- A word matches any part of the text, as a plain substring. Dots, dashes and underscores are ordinary characters, not word breaks, and `%` and `_` match only themselves.

- An item matches when its name holds every word, or when the file name of one of its files holds every word.

- Only the file's own name is searched, not its folder. Downloads with many files that are stored as a single zip only have that zip's name, `{name}.zip`, to match.

- Hashes, links, paths and tags are not searched. Use `tag` to narrow by tag.

- `query` must have 1 to 200 characters after trimming spaces, and at most 10 different words. Otherwise, or when `query` is missing, the response is a 422 `VALIDATION_ERROR`, with each problem in `data`.

### Filtering and paging

- `type` can be repeated, and keeps only those download types.

- `cached` keeps only cached (true) or uncached (false) items.

- `tag` can be repeated (`?tag=favorite&tag=important`), and keeps items with at least one of the tags, ignoring case.

- Filters combine with the query by AND. `offset` and `limit` then page through the matches, and a response holds at most `limit` items.

- A value of the wrong type, such as `type=webdownload` or `cached=maybe`, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.

### Authorization

Requires an API key using the Authorization Bearer Header.


### Example

* Bearer Authentication (ApiKey):

```python
import torbox
from torbox.models.search_downloads_response import SearchDownloadsResponse
from torbox.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.torbox.app
# See configuration.py for a list of all supported configuration parameters.
configuration = torbox.Configuration(
    host = "https://api.torbox.app"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: ApiKey
configuration = torbox.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with torbox.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = torbox.DownloadsApi(api_client)
    query = 'query_example' # str | The words to find in the download's name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required.
    offset = 0 # int | Determines how many matching items to skip. Default is 0. Optional. (optional) (default to 0)
    limit = 1000 # int | Determines the number of items to receive per request. Default is 1000. Optional. (optional) (default to 1000)
    files = False # bool | Include each item's `files` and `expires_at`. Default is false, so the results leave them out unless you set `files=true`. Optional. (optional) (default to False)
    type = ['type_example'] # List[str] | Searches only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. (optional)
    cached = True # bool | Shows only cached (true) or only uncached (false) downloads. Optional. (optional)
    tag = ['tag_example'] # List[str] | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. (optional)

    try:
        # Search Downloads
        api_response = api_instance.search_downloads(query, offset=offset, limit=limit, files=files, type=type, cached=cached, tag=tag)
        print("The response of DownloadsApi->search_downloads:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DownloadsApi->search_downloads: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query** | **str**| The words to find in the download&#39;s name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required. | 
 **offset** | **int**| Determines how many matching items to skip. Default is 0. Optional. | [optional] [default to 0]
 **limit** | **int**| Determines the number of items to receive per request. Default is 1000. Optional. | [optional] [default to 1000]
 **files** | **bool**| Include each item&#39;s &#x60;files&#x60; and &#x60;expires_at&#x60;. Default is false, so the results leave them out unless you set &#x60;files&#x3D;true&#x60;. Optional. | [optional] [default to False]
 **type** | [**List[str]**](str.md)| Searches only these download types, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Repeat it for several types. Optional. | [optional] 
 **cached** | **bool**| Shows only cached (true) or only uncached (false) downloads. Optional. | [optional] 
 **tag** | [**List[str]**](str.md)| Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. | [optional] 

### Return type

[**SearchDownloadsResponse**](SearchDownloadsResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Validation Error |  -  |
**429** | Too Many Requests |  -  |
**500** | Internal Server Error |  -  |
**503** | Service Unavailable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

