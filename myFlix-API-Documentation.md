| Business Logic                                             | Url             | HTTP method |
| ---------------------------------------------------------- | --------------- | ----------- | 
| Return a list of ALL movies to the user                    | /movies         | GET         |
| Return movie data by movie title                           | /movies/[Title] | GET         |
| Return data about a genre by name                          | /movies/[Genre] | GET         |
| Return data about a director by name                       | /movies/[Name]  | GET         |
| Allow new users to register                                | /users          | POST        |                                                                                                
| Allow users to update their username                       | /users/[Name]   | PUT         |
| Allow users to add a movie to their list of favorites      | /favorites      | POST        |
| Allow users to remove a movie from their list of favorites | /favorites      | DELETE      |
| Allow existing users to deregister                         | /users/[Name]   | DELETE      |

| Request Body data format| Response Body data format
| ----------------------- |
| None  |
| None  |
| None  |
| None  |
| A JSON object containing user data formatted like so: `{ name: "Jessica Jones", e-mail: "jessica-jones@domain.com", password: "#"}`|
| None | Text message indicating that username was successfully updated |
| A JSON object containing movie data formatted like so: | Text message indicating that movie was successfully added to favorites list |
| None | Text message indicating that movie was successfully deleted from favorites list |
| None | Text message indicating that user was successfully deleted |
