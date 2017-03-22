```
PUT twitter
{
  "mappings": {
    "tweets": {
      "properties": {
        "location" : {
          "type": "geo_point"
        }
      }
    }
  }
}



POST twitter/_search
{
   "size": 10,
   "_source": {
      "exclude": ["mention", "truncated"]
   },
   "query": {
      "function_score": {
         "query": {
            "exists": {
               "field": "location"
            }
         },
         "functions": [
            {
               "gauss": {
                  "location": {
                     "origin": {
                        "lat": 41,
                        "lon": -74
                     },
                     "scale": "100km"
                  }
               }
            }
         ]
      }
   }
}
```
