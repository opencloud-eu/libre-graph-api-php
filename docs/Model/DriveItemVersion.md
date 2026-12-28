# # DriveItemVersion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The ID of the version. Read-only. | [optional] [readonly]
**last_modified_by** | [**\OpenAPI\Client\Model\IdentitySet**](IdentitySet.md) |  | [optional]
**last_modified_date_time** | **\DateTime** | Date and time the version was last modified. Read-only. | [optional] [readonly]
**size** | **int** | Size of the version content in bytes. Read-only. | [optional] [readonly]
**content** | **string** | The content stream of this version. Use the &#x60;/content&#x60; endpoint of the version to download it. | [optional] [readonly]
**at_microsoft_graph_download_url** | **string** | A pre-authenticated URL that can be used to download the content of this version without providing an Authorization header. The URL is short-lived and cannot be cached.  This annotation is only populated when explicitly requested via &#x60;$select&#x60;, matching the behaviour of the annotation on the driveItem. | [optional] [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
