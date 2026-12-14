# GetWebDownloadResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 
**error** | **str** |  | [optional] 
**detail** | **str** |  | 
**data** | [**GetWebDownloadResponseData**](GetWebDownloadResponseData.md) |  | [optional] 

## Example

```python
from torbox.models.get_web_download_response import GetWebDownloadResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetWebDownloadResponse from a JSON string
get_web_download_response_instance = GetWebDownloadResponse.from_json(json)
# print the JSON string representation of the object
print(GetWebDownloadResponse.to_json())

# convert the object into a dict
get_web_download_response_dict = get_web_download_response_instance.to_dict()
# create an instance of GetWebDownloadResponse from a dict
get_web_download_response_from_dict = GetWebDownloadResponse.from_dict(get_web_download_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


