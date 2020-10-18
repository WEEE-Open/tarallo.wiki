## Get item by not feature
Request:
```http
GET /getItemByNotFeature/{filter}/{notFeature}[/{location}[/{limit}[/{creation}[/{deleted}]]]]
```
Send this request to get a list of items with the feature in `filter` and don't have a feature
specificated in `notFeature`

* `filter` feature that should be there write as `type`=`value`
* `notFeature` Feature that should not be present at all
* `location` Only items that are in a location
* `limit` Maximum number of results
* `creation` creation date (starts from here)
* `deleted` Also count deleted/lost items

Example:
`/getItemByNotFeature/type=cpu/brand` will return the list of CPUs without a brand specificated

## Get recent audit by type
Request:
```http
GET /getRecentAuditByType/{type}[/{howMany}]
```

## Get count by feature
Request:
```http
GET /getCountByFeature/{feature}[/{filter}[/{location}[/{creation[/{deleted[/{cutoff}]]]]]
```
