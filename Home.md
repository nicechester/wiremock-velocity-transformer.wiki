# Wiremock-velocity-transformer - fork by Chester
## Query Parameters
To support query parameter, you need to add expected query parameter names in parameters section of mapping file as following
```
{
    "request": {
        "urlPathPattern": "/resource",
        "method": "GET"
    },
    "response": {
        "status": 200,
        "bodyFileName": "response-test-body.vm",
        "headers": {
            "Content-Type": "application/json"
        },
        "transformerParameters": {
            "query": "startDate,endDate,product-code"
        }
    }
}
```
In this example, we expect three query paramters - startDate, endDate, product-code.
Those parameters are referred as velocity variables like `$query-startDate, $query-endDate, $query-product-code`.
So, following is example template
```
{
#foreach($productCode in $query-product-code)
    "productCode${foreach.count}": "$productCode",
#end
    "startDate": "$query-startDate[0]",
    "endDate": "$query-endDate[0]"
}
```
Query parameters can be repeated.  So, each of variable mapped to a query parameter are array type.
If the path was `http://localhost:8080/resource`, `http://localhost:8080/resource?startDate=2018-01-01&endDate=2018-03-15&product-code=xxx&product-code=yyy` will return following
```
{
  "productCode1": "xxx",
  "productCode2": "yyy",
  "startDate": "2018-01-01",
  "endDate": "2018-03-15"
}
```
## Path Parameters
Path parameter is referred by `$pathParameter` which is array.
For example, consider following mapping.  Note the `urlPathPattern` was used
```
{
    "request": {
        "urlPathPattern": "/resource/.+",
        "method": "GET"
    },
    "response": {
        "status": 200,
        "bodyFileName": "response-test-path.vm",
        "headers": {
            "Content-Type": "application/json"
        }
    }
}
```
And the response template as following
```
{
    "absoluteUri" : "$requestAbsoluteUrl",
    "uri" : "$requestUrl",
    "paths" : "$requestPath",
#foreach($path in $requestPath)
    "path${foreach.count}" : "$path"#if( $foreach.hasNext ),#end
#end

}
```
If you requested `http://localhost:8080/resource/product/111/name/doodle/feature/special/price/100` and you can see following response from wiremock
```
{
  "absoluteUri":"http://localhost:8080/resource/product/111/name/doodle/feature/special/price/100",
  "uri":"/resource/product/111/name/doodle/feature/special/price/100",
  "paths":"[Ljava.lang.String;@2b36c138",
  "path1":"",
  "path2":"resource",
  "path3":"product",
  "path4":"111",
  "path5":"name",
  "path6":"doodle",
  "path7":"feature",
  "path8":"special",
  "path9":"price",
  "path10":"100"
}
```

## DateRangeTool
* Usage: `$dateRange.of(startDateString, endDateString)`
* Date string format: `YYYY-mm-dd`
* Example
```
{
    "dateRanges" : [
#foreach($cur in $dateRange.of($query-startDate[0], $query-endDate[0]))
    "$cur" #if( $foreach.hasNext ),#end
#end
    ]
}
```
For example, `http://localhost:8080/resource?startDate=2018-01-01&endDate=2018-01-04` will return following
```
[
  "2018-01-01",
  "2018-01-02",
  "2018-01-03",
  "2018-01-04"
]
```