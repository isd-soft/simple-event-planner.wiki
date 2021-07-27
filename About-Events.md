## Event
The Event in SEP is an entity that represents an arrangement which takes place inside the company. According to Functional Requirements of the project, the Event has following data:
1. Name. **(required)**
2. Location where event happens. **(required)**
3. Event`s category(categories are created and maintained by SEP admin). **(required)**
4. Description. 
5. Start time and End time. **(required)**
6. List of attendees.
7. Approve status (can be changed by admin). **(required)**
8. Cover image.
9. Attachments.

Moreover, any User can leave comments under every existing event and rate it by leaving a like or dislike.
[Admin](https://github.com/isd-soft/simple-event-planner/wiki/About-Users) can approve or decline event. Once event is approved, it goes to Google Calendar.

Every [User](https://github.com/isd-soft/simple-event-planner/wiki/About-Users) can create, edit, and delete his events. [Admin](https://github.com/isd-soft/simple-event-planner/wiki/About-Users) can browse all events. 

All information is kept in local database.