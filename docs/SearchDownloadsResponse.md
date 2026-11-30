# SearchDownloadsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** |  | 
**error** | **str** |  | [optional] 
**detail** | **str** |  | 
**data** | [**List[SearchDownloadsResponseDataInner]**](SearchDownloadsResponseDataInner.md) |  | [optional] 

## Example

```python
from torbox.models.search_downloads_response import SearchDownloadsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SearchDownloadsResponse from a JSON string
search_downloads_response_instance = SearchDownloadsResponse.from_json(json)
# print the JSON string representation of the object
print(SearchDownloadsResponse.to_json())

# convert the object into a dict
search_downloads_response_dict = search_downloads_response_instance.to_dict()
# create an instance of SearchDownloadsResponse from a dict
search_downloads_response_from_dict = SearchDownloadsResponse.from_dict(search_downloads_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


