We store different types of data in our database.

- Genres
- Users

### Genres

The genres collection is quite simple, it's just a string called name. The value of this string is the genre.

<img src="./resources/database1.png" alt="The contents of the genres collection inside the database" width="1000px">

### Users

The user collection has a little bit more data. It's basically the user's profile.

<img src="./resources/database2.png" alt="The contents of the users collection inside the database" width="1000px">

Here's a nice overview of how the user collection is build:
| **NAME** | **TYPE** | **VALUE** |
|----------|----------|-----------|
| \_id | ObjectId | _jf308fdhg0ghg3_ |
| name | String | _John_ |
| gender | String | _Male_ |
| birthdate | Date | _2000-03-05_ |
| residence | String | _London_ |
| interested*in | String | \_Women* |
| biography | String | _Hello, my name is John :)_ |
| email | String | *john@gmail.com* |
| password | String | _j90f3hag;/2hfeag43gasdg3_ |
| genres | Array | ["Horror", "Thriller"]
| movies | Array | ["Scarface", "Titanic"]
| series | Array | ["Casa Del Papel", "Rick and Morty"]
| createdAt | Date | _2021-03-02T10:12:48.899+00:00_ |
| updatedAt | Date | _2021-03-05T13:11:47.730+00:00_ |
