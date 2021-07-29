# Welcome to the Simple Event Planner wiki!

## Content
1. Introduction
2. Technical info
3. [Viewpoints](https://github.com/isd-soft/simple-event-planner/wiki/Viewpoints)
4. [About Events](https://github.com/isd-soft/simple-event-planner/wiki/About-Events)
5. [About Users](https://github.com/isd-soft/simple-event-planner/wiki/About-Users)
6. [Functional Requirements](https://github.com/isd-soft/simple-event-planner/wiki/Functional-Requirements)
7. [Non Functional Requirements](https://github.com/isd-soft/simple-event-planner/wiki/Non-Functional-Requirements)
8. [Google Calendar Api Integration](https://github.com/isd-soft/simple-event-planner/wiki/Google-Calendar-Api-Integration)
9. [Backend Controllers](https://github.com/isd-soft/simple-event-planner/wiki/Backend-Controllers)
10. [Getting Started](https://github.com/isd-soft/simple-event-planner/wiki/Getting-Started)

***
## Introduction
Simple Event Planner (SEP) is an application that aims to create a platform that would serve as a system for managing the events happening inside the company. The idea is that an employee can create a new event which is organised either by himself or by the company. An employee from Administration team can accept or reject the event, based on internal criteria. If the event is rejected, the owner is notified via email. In case the event is aaccepted, it will be visible for everyone in the company. At the same time, an invitation will be sent to all the employees from the company on their email, asking to confirm or reject their presence.

***
## Technical info
From a technical point of view, the application will represent a distributed system, based on Client-Server pattern. The Server side will share resources and services that a large number of distributed Clients wish to access. Clients initiate interactions with server, invoking services as needed from the server and waiting for the result of those requested. The communication between these two components will be ensured by a REST API. The data the application will work with has to be stored into a database.