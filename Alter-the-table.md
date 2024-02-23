## Adding a Status Column to the Competence Profile Table

We as a group decided to add an extra column in the table competence_profile called status. We achieved this by running a SQL UPDATE statement to add a new column to the table and set the default value to "unhandled".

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