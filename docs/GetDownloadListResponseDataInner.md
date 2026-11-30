# GetDownloadListResponseDataInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download_type** | **str** |  | [optional] 
**id** | **int** |  | [optional] 
**created_at** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**hash** | **str** |  | [optional] 
**download_state** | **str** |  | [optional] 
**download_speed** | **float** |  | [optional] 
**eta** | **float** |  | [optional] 
**progress** | **float** |  | [optional] 
**size** | **int** |  | [optional] 
**active** | **bool** |  | [optional] 
**cached** | **bool** |  | [optional] 
**airlocked** | **bool** |  | [optional] 
**cached_at** | **str** |  | [optional] 
**tags** | **List[str]** |  | [optional] 
**magnet** | **str** |  | [optional] 
**upload_speed** | **float** |  | [optional] 
**seeds** | **int** |  | [optional] 
**peers** | **int** |  | [optional] 
**ratio** | **float** |  | [optional] 
**private** | **bool** |  | [optional] 
**seed_torrent** | **bool** |  | [optional] 
**original_url** | **str** |  | [optional] 

## Example

```python
from torbox.models.get_download_list_response_data_inner import GetDownloadListResponseDataInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetDownloadListResponseDataInner from a JSON string
get_download_list_response_data_inner_instance = GetDownloadListResponseDataInner.from_json(json)
# print the JSON string representation of the object
print(GetDownloadListResponseDataInner.to_json())

# convert the object into a dict
get_download_list_response_data_inner_dict = get_download_list_response_data_inner_instance.to_dict()
# create an instance of GetDownloadListResponseDataInner from a dict
get_download_list_response_data_inner_from_dict = GetDownloadListResponseDataInner.from_dict(get_download_list_response_data_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


