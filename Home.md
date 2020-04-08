## Welcome to the movies-rest wiki!

### App is created to simulate REST API communication.

End points are: **/movies**,  **/comments** and **/top**

Endpoints description:

`GET /movies` - will return list of movies already present in database

`POST /movies` - will require one of the following keyword parameters:

**movie_title** - to add required movie by title, for example:

`POST ../movies/?movie_title=jungle`

**sorting_way** - to sort movies in one of the following ways, by: (id, title, year, director, top_comments), for example:

`POST ../movies/?sorting_way=year`

`GET /comments` - will return list of all comments
`GET /comments/<movie id>` - will return comments for specific movie by it's id (integer value)

Following combination of keywords (**movie_id, comment_body**) is used to post comment body to specific movie by id:

`POST /comments/?movie_id=<int>&comment_body=<comment body>`

`GET /top` - will return movies ranking where first place has movie with maximum comments count

