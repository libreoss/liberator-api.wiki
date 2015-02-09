Deals with content for particular article, and Article ID is extracted from the URL.

`/api/v1/articles/:id/content`

Implements: GET and POST

## GET
Retrieves IDs for content per language with given max count (also per language).

``` json
--->
{
    "language" : "lat_cir",
    "count"    : 10,
}
<---
[ 
  { 
    "language" : "sr_lat", 
    "content"  : [
                  {"id"       : 128, 
                   "revision" : 8,
                   "author"   : "Revision Author", 
                   "time"     : 12387912},
                  {"id"       : 127, 
                   "revision" : 7, 
                   "author"   : "Revision Author", 
                   "time" : 12384723
                  },
                 ]
  }
  { 
    "language" : "sr_cir",
    "content"  : [
                  {"id"       : 158, 
                   "revision" : 0, 
                   "author"   : "Author XYZ", 
                   "time"     : 12323192},
                 ]
  }                
]
```

## POST
Creates new content revision for given article ID (from URL) and given language.

``` json
--->
{
  "language" : "sr_lat",
  "content"  : "actual payload which needs to be posted...",
}
<--
{
  "status" : 0,
  "id"     : 511,
}
```