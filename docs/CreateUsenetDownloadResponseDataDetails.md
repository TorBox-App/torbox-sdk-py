# CreateUsenetDownloadResponseDataDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**auth_id** | **str** |  | [optional] 
**hash** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**size** | **int** |  | [optional] 
**download_id** | **str** |  | [optional] 
**active** | **bool** |  | [optional] 
**created_at** | **str** |  | [optional] 
**updated_at** | **str** |  | [optional] 
**download_state** | **str** |  | [optional] 
**progress** | **float** |  | [optional] 
**download_present** | **bool** |  | [optional] 
**download_finished** | **bool** |  | [optional] 
**files** | [**List[CreateTorrentResponseDataDetailsFilesInner]**](CreateTorrentResponseDataDetailsFilesInner.md) |  | [optional] 
**cached** | **bool** |  | [optional] 
**cached_at** | **str** |  | [optional] 
**tags** | **List[object]** |  | [optional] 

## Example

```python
from torbox.models.create_usenet_download_response_data_details import CreateUsenetDownloadResponseDataDetails

# TODO update the JSON string below
json = "{}"
# create an instance of CreateUsenetDownloadResponseDataDetails from a JSON string
create_usenet_download_response_data_details_instance = CreateUsenetDownloadResponseDataDetails.from_json(json)
# print the JSON string representation of the object
print(CreateUsenetDownloadResponseDataDetails.to_json())

# convert the object into a dict
create_usenet_download_response_data_details_dict = create_usenet_download_response_data_details_instance.to_dict()
# create an instance of CreateUsenetDownloadResponseDataDetails from a dict
create_usenet_download_response_data_details_from_dict = CreateUsenetDownloadResponseDataDetails.from_dict(create_usenet_download_response_data_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


