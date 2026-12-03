# # GeohashDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**precision** | **int** | The geohash length of the returned cells (1-12); higher means finer cells. Required.  Each step multiplies the possible cells by 32, so a high precision over a wide area quickly exceeds the bucket limit described on &#x60;size&#x60;. Clients rendering a map should narrow the query to the visible area as they raise the precision. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
