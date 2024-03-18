## Project Description 
This project endeavors to address the shortcomings of the existing recruitment system employed by an amusement park. Facing issues of instability and persistent bugs, coupled with the unavailability of the original developers, there arises a pressing need for the development of a new, robust, and scalable solution capable of efficiently managing the recruitment process.

Leveraging Java and Spring frameworks, our team embarked on the creation of a web-based application fortified with essential features like Spring Security. Designed to accommodate two primary user roles – applicants and recruiters – the system bifurcates its functionality into two main areas: job application registration and application administration. Applicants are empowered to submit their candidacy for various positions, while recruiters wield the authority to oversee and manage these applications.

Within a tight schedule, our project group worked towards laying a sturdy foundation for future iterations of the project. This entailed not only addressing immediate concerns but also foreseeing the need for seamless continuity beyond our tenure. Consequently, our efforts culminated in the establishment of a framework that seamlessly integrates critical functionalities while remaining open to further development by subsequent project groups. The envisioned handover of this project is intricately woven into the fabric of our undertaking, ensuring a smooth transition and sustained progress in addressing the recruitment needs of the amusement park. 
The tools and frameworks we chose can be found [here](https://github.com/Lillfrallan/IV1201-Project/wiki/Decisions).


## File Structure

```

├───java
│   └───com
│       └───iv1201
│           └───group10
│               └───springInit
│                   │   HireMeApplication.java
│                   │
│                   ├───Config
│                   │       Thymeleaf.java
│                   │
│                   ├───controller
│                   │       ApplicationController.java
│                   │       ErrorHandlerController.java
│                   │
│                   ├───entity
│                   │       Availability.java
│                   │       Competence.java
│                   │       CompetenceProfile.java
│                   │       Person.java
│                   │       Role.java
│                   │
│                   ├───exceptions
│                   │       UserAlreadyExistException.java
│                   │       UserNotFoundException.java
│                   │
│                   ├───repository
│                   │       AvailabilityRepository.java
│                   │       CompetenceProfileRepository.java
│                   │       CompetenceRepository.java
│                   │       PersonRepository.java
│                   │       RoleRepository.java
│                   │
│                   ├───security
│                   │       PersonPrincipal.java
│                   │       Security.java
│                   │       URLHandler.java
│                   │
│                   └───Service
│                       │   ApplyService.java
│                       │   CompetenceProfileService.java
│                       │   CompetenceService.java
│                       │   LoginService.java
│                       │   RecruitmentService.java
│                       │   RegistrationService.java
│                       │
│                       └───interfaces
│                               CompetenceService.java
│
└───resources
    │   application.properties
    │
    ├───static
    │   ├───css
    │   │       styles.css
    │   │
    │   └───fragments
    │           applicantHeader.html
    │           footer.html
    │           recruiterHeader.html
    │
    └───templates
            applicantStatus.html
            availability.html
            competence.html
            error.html
            login.html
            recruiter.html
            register.html
            status.html
            updateStatus.html
```


## Project Structure
Short description of the important folders in the document
### Entity
- Contains entity classes representing domain objects mapped to database tables.
- Includes classes such as `Person`, `Role`, `Competence`, `Availability`, and `CompetenceProfile`.

### Security
- Contains classes related to security configurations, authentication, and authorization.
- `Security.java`: Configuration class for Spring Security settings.
- `PersonPrincipal.java`: Represents the authenticated user's principal details.
- `URLHandler.java`: Defines the authentication success handler for redirecting users.

### Repository
- Houses repository interfaces responsible for database CRUD operations (CRUD operations refer to Create, Read, Update, and Delete operations in programming and database management).
- `PersonRepository.java`: Defines methods for interacting with the Person entity.
- `RoleRepository.java`: Manages database operations related to user roles.
- Other repository interfaces handle data access for their respective entities.

### Service
- Houses service classes responsible for implementing business logic and interacting with repositories.
- `LoginService.java`: Manages user authentication and loads user details.
- `RegistrationService.java`: Handles user registration and account creation.
- `RecruitmentService.java`: Manages recruitment-related operations.
- `CompetenceService.java`: Defines interfaces for competence-related operations.
- Other service classes perform specific application functionalities.

### Controller
- Contains controller classes responsible for handling HTTP requests, processing user input, and returning appropriate responses.
- `ApplicationController.java`: Handles general application requests.
- `ErrorHandlerController.java`: Manages error handling and displays error pages.
- Other controller classes handle specific request mappings and interact with services.

### Templates
- Contains HTML templates used for rendering dynamic web pages.
- Includes files like `login.html`, `register.html`, `error.html`, `applicantStatus.html`, etc.

## Getting Started
We got an existing database with the current applicants and recruiters. We only added a new column which you can find out how to  [here](https://github.com/Lillfrallan/IV1201-Project/wiki/Alter-the-table). Once you have the file `existing-database.sql`here is how you add it locally to your computer.

### Connecting to an Existing Database

#### Using pgAdmin

1. **Open pgAdmin:**
   Launch pgAdmin on your system. It's usually accessible through your applications menu or desktop shortcut.

2. **Connect to PostgreSQL Server:**
   Connect to the PostgreSQL server where you want to create the database. Enter the necessary connection details such as Host, Port, Username, and Password.

3. **Navigate to SQL Tool:**
   Once connected, navigate to the "Tools" menu and select "Query Tool" or simply click on the SQL Tool icon in the toolbar. This will open a new SQL query editor window.

4. **Load the SQL Script:**
   In the SQL query editor, open your SQL script file containing the database schema and data definition commands.

5. **Execute the Script:**
   Execute the script by clicking the "Execute" button or by pressing the shortcut key (usually F5).

6. **Verify Execution:**
   Check for any errors or warnings in the message panel. If there are no errors, the database should have been created successfully.

7. **View the Database:**
   Verify that the database has been created by expanding the "Databases" node in the pgAdmin browser tree.

#### Connecting to IntelliJ IDEA

1. **Get PostgreSQL JDBC Driver:**
   Download the PostgreSQL JDBC driver (.jar file) from the official PostgreSQL website or Maven Central Repository.

2. **Add JDBC Driver to IntelliJ IDEA:**
   Add the PostgreSQL JDBC driver to your project dependencies in IntelliJ IDEA.

3. **Create a New Data Source:**
   Open the Database tool window in IntelliJ IDEA and add a new PostgreSQL data source.

4. **Configure Data Source:**
   Enter the connection details such as Host, Port, Database, Username, and Password.

5. **Test Connection:**
   Test the connection to verify that IntelliJ IDEA can connect to the PostgreSQL database.

6. **Explore Database:**
   Once connected, explore the database structure and perform various database-related tasks directly from IntelliJ IDEA.

### Application Configuration

When your database is up and running, configure your application to connect to it by adding the following lines to your `application.properties` file:

```properties
spring.datasource.url=jdbc:postgresql://{HOST NAME}:{PORT NUMBER}/{DATABASE NAME}
spring.datasource.username={USER NAME}
spring.datasource.password={PASSWORD}
```

### Running the Application Locally

To run the application locally, follow these steps:

1. **Using IntelliJ IDEA Ultimate:**
- Open your project in IntelliJ IDEA Ultimate.
- Ensure that the project is configured correctly and all dependencies are resolved.
- Click the green play button in IntelliJ IDEA to run the application.
- Make sure "HireMeApplication" is selected as the main class before running the app.

    **OR**

2. **Using the Terminal:**
- Navigate to the root folder of your project in the terminal.
- Run the following command:

```
mvn spring-boot:run
```
- The application will start, and you can access it at [http://localhost:8080/login](http://localhost:8080/login).

### Database Management

For database management, IntelliJ IDEA Ultimate provides support for connecting to a database locally or remotely and altering data for simple testing of data value-dependent functionalities such as being an applicant or a recruiter. It's recommended to use a local database since other hidden requirements might apply with a remote database.
