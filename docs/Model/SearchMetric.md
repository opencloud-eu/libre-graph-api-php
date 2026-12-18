# # SearchMetric

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** | Echoes the &#x60;kind&#x60; of the corresponding &#x60;metricDefinition&#x60;, allowing consumers (and the search service&#39;s cross-space merge layer) to pick the right reducer when combining results. | [optional]
**value** | **float** | The scalar result of the metric. Absent for a date field, see &#x60;valueDateTime&#x60;. | [optional]
**value_date_time** | **\DateTime** | The result of the metric on a date field, truncated to milliseconds. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
