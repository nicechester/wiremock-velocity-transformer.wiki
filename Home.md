# Welcome to the wiremock-velocity-transformer - fork by Chester!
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

## DateRangeTool
* Usage: `$dateRange.of(startDateString, endDateString)`
* Date string format: `YYYY-mm-dd`
* Example
```
{
#set($myRange = $dateRange.of($query-startDate[0], $query-endDate[0]))
    "dateRanges" : [
#foreach($cur in $myRange)
    "$cur" #if($foreach.count != $myRange.size()),#end
#end
    ]
}
```
If the path was `/resource`, `http://localhost:8080/resource?startDate=2018-01-01&endDate=2018-01-04` will return following
```
[
  "2018-01-01",
  "2018-01-02",
  "2018-01-03",
  "2018-01-04"
]
```