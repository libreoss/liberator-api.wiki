# Description
This endpoint should provide access to list of all articles in the liberator database.

# Methods
Implements: GET, POST

### GET
Retrieves the list of all articles meeting give criteria.

| parameter | description      |
|----------:|------------------|
|sort       | sorting criteria |
|filter     | filter criteria  |
|count      | n-elements to get|
|offset     | used for pagination |

#### Response

- Article List
 - Article Row
  - Article Titles : { id, language, title }
  - Author : {id, username }
  - Serie Title : { serie ID, serie title, language }
  - Serie Part
  - Section ID
  - Issue ID
  - has Article Content - {id, language, revision }
  - State

### POST
Adds new Article and Article Title objects and connects them.

- Article Title
 - Language ID
 - Title
- Article
 - Author ID
 - Serie ID (can be null)
 - Serie Part (can be null)

### PUT/PATCH
PUT and PATCH should be prohibited. Changing data for some particular Article should be done on `/article/:id`.