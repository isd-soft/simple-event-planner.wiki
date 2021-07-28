| Service | REST Controller Class | REST Controller Path | HTTP Method | Scope |
| --- | --- | --- | --- | --- | 
| UserService | AuthController | /login | POST |
| UserService | AuthController | /register | POST |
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
| UserService | UserController | /users/full | GET |
| UserService | UserController | /users/{id} | GET |
| UserService | UserController | /users | PUT |
| UserService | UserController | /users/{id} | DELETE |



