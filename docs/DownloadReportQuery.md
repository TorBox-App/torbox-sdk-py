# DownloadReportQuery


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The ID of the download to report. Required. | 
**reason** | [**DownloadReportReason**](DownloadReportReason.md) | Why the download is reported, one of &#x60;not_working&#x60;, &#x60;malware&#x60;, &#x60;copyright&#x60;, &#x60;slow_download&#x60;, &#x60;illicit_content&#x60; or &#x60;missing_files&#x60;. Required. | 
**comment** | **str** | More detail about the problem, at most 500 characters. Accented letters are reduced to their base letter and other characters outside plain ASCII are removed. Optional. | [optional] 
**type** | [**DownloadReportType**](DownloadReportType.md) | The download&#39;s type, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Required. | 

## Example

```python
from torbox.models.download_report_query import DownloadReportQuery

# TODO update the JSON string below
json = "{}"
# create an instance of DownloadReportQuery from a JSON string
download_report_query_instance = DownloadReportQuery.from_json(json)
# print the JSON string representation of the object
print(DownloadReportQuery.to_json())

# convert the object into a dict
download_report_query_dict = download_report_query_instance.to_dict()
# create an instance of DownloadReportQuery from a dict
download_report_query_from_dict = DownloadReportQuery.from_dict(download_report_query_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


