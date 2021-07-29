# Backend
## Install PostgreSQL 
1. Install PostgreSQL 13.
2. Create a database.
3. Create a user named user_sep with password admin.
3. Create a schema named event-planer.
## Install IDE
1. Install IntelliJ IDEA, any version.
2. Make sure Maven will resolve and download all of the dependencies.
3. Make some adjustments to application.properties file regarding database connection configuration, which is:
`spring.datasource.url=jdbc:postgresql://localhost:5432/event-planer`
`spring.datasource.username=user_sep`
`spring.datasource.password=admin`
`spring.datasource.driver-class-name=org.postgresql.Driver`
4. Run the project.
5. To test some of the REST API endpoints, you can navigate to [this page](https://simple-event-planner.herokuapp.com/swagger-ui.html). You can test using Swagger even without running the project. You will need a token for most of endpoints, so generate yourself one using [this endpoint](https://simple-event-planner.herokuapp.com/swagger-ui/index.html?configUrl=/v3/api-docs/swagger-config#/auth-controller/login), email: "admin@email.com", password: "password". For more information, go to [this](https://github.com/isd-soft/simple-event-planner/wiki/Backend-Controllers) page.
# Frontend
1. Install latest version of NodeJS and npm.
2. Install latest version of Angular CLI 
3. Go to frontend directory, and open a CMD.
4. Run command "npm install" to install all the required libraries locally.
5. Run command "ng serve" to run the application. When it is up, navigate to localhost:4200/
6. Since frontend is for administrators only, please log in with email: "admin@email.com", password: "password".