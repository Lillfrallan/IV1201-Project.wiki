
## Maven:
**Maven** is a build automation tool used primarily for Java projects. It simplifies the build process by managing project dependencies, compiling code, and packaging artifacts.
Correlation: Maven integrates seamlessly with Java projects, facilitating dependency management and project structuring.

## Spring:
**Spring** is a comprehensive framework for building enterprise Java applications. It provides extensive support for dependency injection, aspect-oriented programming, and various other features for building robust and scalable applications.
Correlation: Spring is often used in conjunction with Maven for dependency management and project configuration. Maven simplifies the integration of Spring dependencies into a project.

## Thymeleaf for Server Side Rendering:
**Thymeleaf** is a modern server-side Java template engine for web applications. It enables developers to create dynamic web pages by seamlessly integrating server-side logic with HTML templates.
Correlation: Thymeleaf works well with Spring, allowing us to easily integrate dynamic content into Spring-based web applications. Maven simplifies the management of Thymeleaf dependencies.

## PostgreSQL:
**PostgreSQL** is a powerful open-source relational database management system (RDBMS). It offers robust features, including ACID compliance, data integrity, and support for complex queries.
Correlation: Spring provides excellent support for integrating with relational databases like PostgreSQL, offering features such as Spring Data JPA for seamless database access. Git can be used for version control when collaborating on database schema changes.

## IDE IntelliJ:
**IntelliJ IDEA** is a popular integrated development environment (IDE) for Java development. It offers advanced features such as intelligent code completion, refactoring tools, and built-in support for various frameworks.
Correlation: IntelliJ IDEA provides comprehensive support for Maven, Spring, and Thymeleaf, offering seamless integration and productivity enhancements for us working with these technologies/frameworks.

## Git and GitHub:
**Git** is a distributed version control system used for tracking changes in source code during software development. **GitHub** is a web-based platform that provides hosting for Git repositories and collaborative features for software development projects.
Correlation: Git and GitHub are essential tools for managing source code versions, facilitating collaboration in our group, and ensuring code integrity. They integrate seamlessly with Maven and IntelliJ IDEA, allowing for efficient project management and collaboration.

## Java 17:
**Java 17** is what the group decided to use. It is the latest long-term support (LTS) release of the Java programming language. It offers new features, performance improvements, and enhanced security updates.
Correlation: Maven, Spring, Thymeleaf, PostgreSQL, IntelliJ IDEA, and Git/GitHub all support Java 17, enabling us to leverage the latest language features and enhancements in our project.

## Branching
We maintain two primary branches in our version control workflow: main and development. Our development activities are conducted on the development branch, where ongoing work and new features are implemented. The main branch serves as our production-ready branch, housing completed and stable versions of our software.
It's important to note that all feature branches are created from the development branch. This ensures that new features are developed and tested within the development environment before being merged into the main branch for deployment to production.

---
## 2024-02-21
### Adding a Status Column to the Competence Profile Table

We as a group decided to add an extra column in the table competence_profile called status. We achieved this by running a SQL UPDATE statement to add a new column to the table and set the default value to "unhandled". This is too be able to see/change the status of an applicant on the recruiter page. How to do it is found in the 

Here's how you can do it:


```sql
ALTER TABLE competence_profile
ADD COLUMN status VARCHAR(50) DEFAULT 'unhandled';
```
To run the SQL query in pgAdmin, you can follow these steps:

1. Open pgAdmin and connect to your PostgreSQL database server.
2. In the left sidebar, navigate to the database where your competence_profile table is located.
3. Right-click on the database and choose "Query Tool" from the context menu. This will open a new query editor window.
4. Paste the SQL query into the query editor.
5. Make sure you have selected the correct database from the dropdown menu at the top of the query editor.
6. Click on the "Execute" button or press F5 to run the query.


Once you execute the query, pgAdmin will execute it against your database, and you'll see the result in the query result panel. Make sure to review the query carefully before executing it to avoid any unintended changes to your database.

