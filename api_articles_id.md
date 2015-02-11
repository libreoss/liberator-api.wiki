Endpoint for accessing particular article by ID. Article ID can and should be extracted from the URL.

`/api/v1/articles/:id`

Implements GET and PATCH.

## GET
Should get info on particular Article.

``` json
--->
{}
<--
{
  "id"             : 128,
  "state"          : "original",
  "section_id"     : null,
  "section_part"   : null,
  "issue_id"       : 18,
  "title_id_arr"   : [ 23, 42 ],
  "content_id_arr" : [ 512, 128 ],
}
```