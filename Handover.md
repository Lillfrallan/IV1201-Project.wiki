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
