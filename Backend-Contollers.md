## Authentication Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| UserService | AuthController | /login | POST |  |
| UserService | AuthController | /register | POST |
## Event Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| EventService | EventController | /events | GET |
| EventService | EventController | /events/{eventId} | GET |
| EventService | EventController | /events | POST |
| EventService | EventController | /events/{eventId} | PUT |
| EventService | EventController | /events/approve-event/{eventId} | PUT |
| EventService | EventController | /events/{eventId} | DELETE |
| EventService | EventController | /events/unapproved | GET |
| EventService | EventController | /events/approved | GET |
| EventService | EventController | /events/my-events | GET |
| EventService | EventController | /events/files/{id} | GET |
| EventService | EventController | /events/files/{id} | DELETE |
## User Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| UserService | UserController | /users/full | GET |
| UserService | UserController | /users/{id} | GET |
| UserService | UserController | /users | PUT |
| UserService | UserController | /users/{id} | DELETE |
## Event Category Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| EventCategoryService | EventCategoryController | /categories | GET |
| EventCategoryService | EventCategoryController | /categories | POST |
| EventCategoryService | EventCategoryController | /categories/{categoryId} | PUT |
| EventCategoryService | EventCategoryController | /categories/{categoryId} | DELETE |
## Comments and Reactions Components
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| CommentService | CommentController | /comments/{eventId} | POST | Creates a comment for a certain event |
| CommentService | CommentController | /comments/{commentId} | DELETE | Deletes a comment |
| CommentService | CommentController | /comments/{commentId} | PUT | |
| ReactionService | ReactionController | /reactions/events/{eventId} | POST |
| ReactionService | ReactionController | /reactions/comments/{commentId} | POST |
## Statistics Component
| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| StatisticsService | StatisticsController | /statistics | GET |

