```
PUT realestate
{
   "mappings": {
      "offer": {
         "properties": {
            "type": {
               "type": "keyword"
            },
            "price": {
               "type": "long"
            },
            "location_city": {
               "type": "keyword"
            },
            "location_geo": {
               "type": "geo_point"
            }
         }
      },
      "savedsearch": {
         "properties": {
            "customer_id": {
               "type": "keyword"
            },
            "search": {
               "type": "percolator"
            }
         }
      }
   }
}

PUT realestate/savedsearch/d1
{
    "customer_id" : "otto@huber.de",
    "name" : "apartments",
    "search" : {
        "match": {
           "location_city" : "München"
        }
    }
}

POST /realestate/_search
{
   "query": {
      "percolate": {
         "field": "search",
         "document_type": "offer",
         "document": {
            "price" : 299000,
            "location_city": "München",
            "location_geo" : {"lat" : 48.16, "lon" : 11.58}
         }
      }
   }
}

```