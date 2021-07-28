## Authentication Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| UserService | AuthController | /login | POST | Log In |
| UserService | AuthController | /register | POST | Register a new User |
## Event Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| EventService | EventController | /events | GET | Get all Events |
| EventService | EventController | /events/{eventId} | GET | Get certain Event with specified {id} |
| EventService | EventController | /events | POST | Create a new Event |
| EventService | EventController | /events/{eventId} | PUT | Update existing event |
| EventService | EventController | /events/approve-event/{eventId} | PUT | Approve event |
| EventService | EventController | /events/{eventId} | DELETE | Delete an Event |
| EventService | EventController | /events/unapproved | GET | Get unapproved Events |
| EventService | EventController | /events/approved | GET | Get approved Events |
| EventService | EventController | /events/my-events | GET | Get events created by a currently logged User |
| EventService | EventController | /events/files/{id} | GET | Get Attachments of a certain Event |
| EventService | EventController | /events/files/{id} | DELETE | Delete Attachments of a certain Event |
## User Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| UserService | UserController | /users/full | GET | Get info about all Users |
| UserService | UserController | /users/{id} | GET | Get full info about certain User with specified {id} |
| UserService | UserController | /users | PUT | Update a User |
| UserService | UserController | /users/{id} | DELETE | Delete a User |
## Event Category Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| EventCategoryService | EventCategoryController | /categories | GET | Get all Categories |
| EventCategoryService | EventCategoryController | /categories | POST | Add a new Category |
| EventCategoryService | EventCategoryController | /categories/{categoryId} | PUT | Update a Category |
| EventCategoryService | EventCategoryController | /categories/{categoryId} | DELETE | Delete a Category |
## Comments and Reactions Components
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| CommentService | CommentController | /comments/{eventId} | POST | Create a comment for a certain event |
| CommentService | CommentController | /comments/{commentId} | DELETE | Delete a comment |
| CommentService | CommentController | /comments/{commentId} | PUT | Update a comment |
| ReactionService | ReactionController | /reactions/events/{eventId} | POST | Set a reaction for a certain event |
| ReactionService | ReactionController | /reactions/comments/{commentId} | POST | Set a reaction for a certain comment |
## Statistics Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| StatisticsService | StatisticsController | /statistics | GET | Get server statistics |

***

NOTE: For more complete information, please visit [https://simple-event-planner.herokuapp.com/swagger-ui.html](https://simple-event-planner.herokuapp.com/swagger-ui.html)
