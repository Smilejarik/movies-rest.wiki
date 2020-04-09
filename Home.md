## Welcome to the movies-rest wiki!

### App is created to simulate REST API communication.

**All API tests can be performed in Postman desktop application,**
**Postman settings: Method: POST; Body: x-www-form-urlencoded, keys and values like examples below.**

End points are: **/movies**,  **/comments** and **/top**

Endpoints description:

`GET /movies` - will return list of movies already present in database

`POST /movies` - will require one of the following keyword parameters:

**movie_title** - to add required movie by title, for example:

`POST ../movies/?movie_title=jungle`

Postman request settings:
![Postman settings](https://github.com/Smilejarik/movies-rest/blob/master/api_screenshots/post02.jpg)

will result following console output:
![console](https://github.com/Smilejarik/movies-rest/blob/master/api_screenshots/post01.jpg)

Heroku Postman example of add movie:
![Add movie heroku](https://github.com/Smilejarik/movies-rest/blob/master/api_screenshots/post03.jpg)

**sorting_way** - to sort movies in one of the following ways, by: (id, title, year, director, top_comments), for example:

`POST ../movies/?sorting_way=year`

`GET /comments` - will return list of all comments
`GET /comments/<movie id>` - will return comments for specific movie by it's id (integer value)

Following combination of keywords (**movie_id, comment_body**) is used to post comment body to specific movie by id:

`POST /comments/?movie_id=<int>&comment_body=<comment body>`

Heroku Postman comments example:
![Comments postman](https://github.com/Smilejarik/movies-rest/blob/master/api_screenshots/post04.jpg?raw=true)

`GET /top` - will return movies ranking where first place has movie with maximum comments count

Looking forward for your feedback.

Best regards,
Iaroslav
