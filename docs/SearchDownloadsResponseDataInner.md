# SearchDownloadsResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download_type** | **str** |  | [optional] 
**id** | **int** |  | [optional] 
**created_at** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**hash** | **str** |  | [optional] 
**magnet** | **str** |  | [optional] 
**download_state** | **str** |  | [optional] 
**download_speed** | **float** |  | [optional] 
**upload_speed** | **float** |  | [optional] 
**seeds** | **int** |  | [optional] 
**peers** | **int** |  | [optional] 
**ratio** | **float** |  | [optional] 
**eta** | **float** |  | [optional] 
**progress** | **float** |  | [optional] 
**size** | **int** |  | [optional] 
**active** | **bool** |  | [optional] 
**cached** | **bool** |  | [optional] 
**airlocked** | **bool** |  | [optional] 
**private** | **bool** |  | [optional] 
**seed_torrent** | **bool** |  | [optional] 
**cached_at** | **str** |  | [optional] 
**tags** | **List[str]** |  | [optional] 

## Example

```python
from torbox.models.search_downloads_response_data_inner import SearchDownloadsResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of SearchDownloadsResponseDataInner from a JSON string
search_downloads_response_data_inner_instance = SearchDownloadsResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(SearchDownloadsResponseDataInner.to_json())

# convert the object into a dict
search_downloads_response_data_inner_dict = search_downloads_response_data_inner_instance.to_dict()
# create an instance of SearchDownloadsResponseDataInner from a dict
search_downloads_response_data_inner_from_dict = SearchDownloadsResponseDataInner.from_dict(search_downloads_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


