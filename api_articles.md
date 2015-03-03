# Description
This endpoint should provide access to list of all articles in the liberator database.

# Methods
Implements: GET, POST

### GET
Retrieves the list of all articles meeting given criteria.

``` json
client ---> server
{
   "verbosity" : 1,
   "sort"      : [{ "field":"author", "order"    : 0 }],
   "filter"    :  { "author_id":1   , "state_id" : 3 }, 
}

client <--- server { "verbosity": 1}
[
  { 
    "titles"       : [ 
                       {"id"          : 13, 
                        "language_id" : 1, 
                        "title"       : "Example title 1"
                       }, 
                       {"id"          : 14, 
                        "language_id" : 2, 
                        "title"       : "Example title 2"} 
                     ],
    "author"       : { "id" : 18, "name" : "Author Authorous" },
    "serie"        : { "id" : 23, "name" : "Beagle Bone Black", "part" : 1 },
    "section_id"   : 7,
    "issue_id"     : null,
    "content"      : [
                       { "id" : 128, "language_id" : 1, "rev" : 0 },
                       { "id" : 129, "language_id" : 2, "rev" : 3 },
                     ],
    "state_id"     : 1,
  }
]

client <--- server { "verbosity" : 0 }
[
  { 
    "titles"       : [ 13, 14, 2 ],
    "author"       : 18,
    "serie"        : 23,
    "serie_part"   : 1,
    "issue_id"     : null,
    "content"      : [ 128, 129 ],
    "state_id"     : 1,
  }
]
```

### POST
Adds new Article and Article Title objects and connects them.

``` json
--->
{
   "article_title" : { "language_id"  : 1, 
                       "title"        : "Example title 2"},
   "article"       : { "author_id" : 13, 
                       "serie_id"  : null, 
                       "part"      : null},
}

<---
{
   "article_title" : { "status" : 0, "id" : 128, "revision" },
   "article"       : { "status" : 0, "id" : 16  },
}
```

### PUT/PATCH
PUT and PATCH should be prohibited. Changing data for some particular Article should be done on `/article/:id`.


### Working example
```json
{
    "state": "1",
    "authors": ["1"],
    "titles": [{
        "title": "Article Title",
        "language": "1"
     }], 
    "contents": [{
        "content": "Article content",
        "language": "1"
    }]
}
```

Result:
```json
{
    "id": 1, 
    "authors": [
        1
    ], 
    "state": 1, 
    "section": null, 
    "serie": null, 
    "serie_part": null, 
    "issue": null, 
    "titles": [
        {
            "title": "Article Title", 
            "language": 1, 
            "revision": null, 
            "revision_author": 1
        }
    ], 
    "contents": [
        {
            "content": "Article content", 
            "language": 1, 
            "revision": null, 
            "revision_author": 1
        }
    ]
}
```