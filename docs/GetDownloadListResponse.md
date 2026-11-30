# GetDownloadListResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 
**error** | **str** |  | [optional] 
**detail** | **str** |  | 
**data** | [**List[GetDownloadListResponseDataInner]**](GetDownloadListResponseDataInner.md) |  | [optional] 

## Example

```python
from torbox.models.get_download_list_response import GetDownloadListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetDownloadListResponse from a JSON string
get_download_list_response_instance = GetDownloadListResponse.from_json(json)
# print the JSON string representation of the object
print(GetDownloadListResponse.to_json())

# convert the object into a dict
get_download_list_response_dict = get_download_list_response_instance.to_dict()
# create an instance of GetDownloadListResponse from a dict
get_download_list_response_from_dict = GetDownloadListResponse.from_dict(get_download_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


