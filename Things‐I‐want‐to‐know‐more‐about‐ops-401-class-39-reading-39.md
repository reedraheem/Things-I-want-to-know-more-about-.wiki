# Readings: SQLi with Burp Suite, WebGoat



# What is SQL injection?
SQL injection is a type of cyber attack that targets web applications by manipulating the input fields that interact with a database. It occurs when an attacker inserts malicious SQL (Structured Query Language) statements into input fields, such as text boxes or URL parameters, with the intent of altering the application's database queries. This can lead to unauthorized access, data manipulation, and potentially full control over the database and the application.




# Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
Suppose there's a web application with a login page that uses the following SQL query to check user credentials:SELECT * FROM users WHERE username = '<username>' AND password = '<password>';The application takes user inputs for the username and password fields and then constructs the SQL query.

Imagine an attacker wants to bypass the login and gain access without knowing a valid username and password. They input the following into the username field:[' OR '1'='1'; --] When this input is injected into the SQL query, it becomes:SELECT * FROM users WHERE username = '' OR '1'='1'; --' AND password = '<password>';

So basically step by step The injected ' OR '1'='1'; -- part causes the SQL query to always evaluate to true because '1'='1' is always true in SQL.
The -- at the end of the input is a comment in SQL, which causes the rest of the original query (including the password check) to be ignored.
As a result, the SQL query executed by the database becomes: SELECT * FROM users WHERE username = '' OR '1'='1'

This query retrieves all rows from the users table where either the username is empty or '1'='1' is true. In other words, it fetches all user records from the table.


# What are some ways to prevent SQL injection attacks on a web server?

ORMs (Object-Relational Mapping):Use Object-Relational Mapping frameworks, which provide an abstraction layer between the application code and the database. ORMs handle SQL interactions, reducing the risk of injection vulnerabilities.

Escaping and Encoding:If you can't use parameterized queries, ensure you properly escape or encode user inputs before including them in SQL queries. This helps neutralize malicious characters.

Avoid Dynamic SQL Generation:Refrain from dynamically generating SQL queries by concatenating strings. Instead, use parameterized queries or prepared statements.

Regular Updates and Patching:Keep your web application, database, and related software up to date with the latest security patches. Vulnerabilities that can lead to SQL injection might be addressed in updates.