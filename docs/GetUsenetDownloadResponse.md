# GetUsenetDownloadResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 
**error** | **str** |  | [optional] 
**detail** | **str** |  | 
**data** | [**GetUsenetDownloadResponseData**](GetUsenetDownloadResponseData.md) |  | [optional] 

## Example

```python
from torbox.models.get_usenet_download_response import GetUsenetDownloadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetUsenetDownloadResponse from a JSON string
get_usenet_download_response_instance = GetUsenetDownloadResponse.from_json(json)
# print the JSON string representation of the object
print(GetUsenetDownloadResponse.to_json())

# convert the object into a dict
get_usenet_download_response_dict = get_usenet_download_response_instance.to_dict()
# create an instance of GetUsenetDownloadResponse from a dict
get_usenet_download_response_from_dict = GetUsenetDownloadResponse.from_dict(get_usenet_download_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


