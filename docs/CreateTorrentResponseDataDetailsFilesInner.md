# CreateTorrentResponseDataDetailsFilesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**md5** | **object** |  | [optional] 
**hash** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**size** | **int** |  | [optional] 
**zipped** | **bool** |  | [optional] 
**s3_path** | **str** |  | [optional] 
**infected** | **bool** |  | [optional] 
**mimetype** | **str** |  | [optional] 
**short_name** | **str** |  | [optional] 
**absolute_path** | **str** |  | [optional] 
**opensubtitles_hash** | **object** |  | [optional] 

## Example

```python
from torbox.models.create_torrent_response_data_details_files_inner import CreateTorrentResponseDataDetailsFilesInner

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTorrentResponseDataDetailsFilesInner from a JSON string
create_torrent_response_data_details_files_inner_instance = CreateTorrentResponseDataDetailsFilesInner.from_json(json)
# print the JSON string representation of the object
print(CreateTorrentResponseDataDetailsFilesInner.to_json())

# convert the object into a dict
create_torrent_response_data_details_files_inner_dict = create_torrent_response_data_details_files_inner_instance.to_dict()
# create an instance of CreateTorrentResponseDataDetailsFilesInner from a dict
create_torrent_response_data_details_files_inner_from_dict = CreateTorrentResponseDataDetailsFilesInner.from_dict(create_torrent_response_data_details_files_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


