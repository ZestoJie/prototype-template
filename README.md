# Java + Javalin + MySQL Starter

A backend starter for KyusiLab using Java 21, Javalin 7, Maven, and MySQL.

The template serves a webpage, connects to MySQL, and provides an API endpoint for checking the database connection.

## Features

- Java backend with Javalin.
- MySQL connection through JDBC.
- HTML and JavaScript served by Javalin.
- Database credentials read from environment variables.
- Health endpoint that executes `SELECT 1`.
- Browser page displaying the connection result.

Application tables, login, role permissions, and KyusiLab workflows still require implementation.

## Requirements

- JDK 21
- Apache Maven or NetBeans with bundled Maven
- MySQL Community Server
- A MySQL client for running SQL
- NetBeans or another Java IDE

Internet access is required for the initial Maven dependency download.

## Dependencies

Dependencies are configured in `pom.xml`.

| Dependency | Purpose |
| --- | --- |
| Javalin | Web server and API routes |
| MySQL Connector/J | JDBC connection to MySQL |
| Jackson | JSON conversion |
| SLF4J Simple | Console logging |
| Password4j | Password hashing when authentication is implemented |

## Folder Structure

```text
backend-template/
├── pom.xml
├── README.md
├── .gitignore
├── sql/
│   └── 01_create_database.sql
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── template/
        │           ├── App.java
        │           ├── Database.java
        │           └── DatabaseTest.java
        └── resources/
            └── public/
                ├── index.html
                ├── css/
                │   └── style.css
                └── js/
                    └── app.js
```

All three Java files use this package declaration:

```java
package com.template;
```

Maven generates the `target` folder during builds.

## 1. Create the Database and Account

Start MySQL and connect using an administrator account.

The repository includes `sql/01_create_database.sql`, which creates the database and application account only. It does not create application tables or define the hackathon schema.

Open the script and replace `REPLACE_WITH_YOUR_PASSWORD` before running it as an administrator.

The script updates the existing account password to the replacement value, so coordinate the password with the team before running it.

Verify its permissions:

```sql
SHOW GRANTS FOR 'templatetester'@'localhost';
```

The application account has permission to read and modify database records. Application tables will be added later when the hackathon schema is defined.

## 2. Configure Environment Variables

On Windows:

1. Search for **Edit environment variables for your account**.
2. Under **User variables**, add the following entries.
3. Save all dialogs.
4. Completely close and reopen your IDE and terminal.

| Variable | Value |
| --- | --- |
| `DB_URL` | `jdbc:mysql://localhost:3306/templatetester` |
| `DB_USER` | `templatetester` |
| `DB_PASSWORD` | The password assigned to the application account |

Enter values without surrounding quotes or extra spaces.

Java reads these values through `System.getenv()`. This template does not automatically load `.env` files.

Keep actual passwords out of source files and Git commits.

## 3. Build and Run in NetBeans

1. Open the project folder containing `pom.xml`.
2. Configure the project to use JDK 21.
3. Open **Project Properties → Run**.
4. Set the main class to:

   ```text
   com.template.App
   ```

5. If `pom.xml` contains an `exec.mainClass` property, set it to:

   ```xml
   <exec.mainClass>com.template.App</exec.mainClass>
   ```

6. Select **Clean and Build**.
7. Run `App.java` or select **Run Project**.

The console should show:

```text
Listening on http://127.0.0.1:7070/
```

Keep the Java process running while using the website.

To stop the server, use the IDE's Stop button.

## 4. Test the Database Independently

Run `DatabaseTest.java`.

Expected output:

```text
MySQL connection successful!
Account: templatetester@localhost
Database: templatetester
```

This confirms that Java can authenticate and connect to the database.

## 5. Test the Complete Connection

Start `App.java`, then open:

```text
http://127.0.0.1:7070/
```

The page should display:

```text
Frontend, Javalin, and MySQL are connected!
```

You can also inspect the API response directly:

```text
http://127.0.0.1:7070/api/health
```

Expected response:

```json
{
  "status": "ok",
  "message": "Frontend, Javalin, and MySQL are connected!"
}
```

JSON property order may differ.

The endpoint executes `SELECT 1`. It verifies database connectivity; application table structure and record permissions need their own checks.

## How the Connection Works

1. The browser loads `index.html` from Javalin.
2. The page loads `/js/app.js`.
3. JavaScript requests `/api/health`.
4. Javalin calls the Java route handler.
5. Java opens a MySQL connection and executes `SELECT 1`.
6. Javalin returns a JSON response.
7. JavaScript displays the result on the page.

The frontend and API share the same server address.

The server binds to `127.0.0.1`, making it accessible on the computer running it.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Missing environment variables | Verify all three variables and restart the IDE. |
| Access denied for `templatetester` | Verify the MySQL account password and `DB_PASSWORD`. |
| Unknown database | Confirm `templatetester` exists and matches `DB_URL`. |
| Communications link failure | Confirm MySQL is running on port 3306. |
| No suitable JDBC driver | Check Connector/J in `pom.xml`, then rebuild. |
| Cannot find the old `BackendTemplate` class | Update the main class to `com.template.App`. Check `nbactions.xml` for an old override if present. |
| API works but the homepage returns 404 | Check `src/main/resources/public/index.html`, then rebuild and restart. |
| Page stays on “Checking connection...” | Verify `public/js/app.js` and inspect the browser console. |
| Port 7070 already in use | Stop the previously running server before starting another. |

The HTML script reference should be:

```html
<script src="/js/app.js" defer></script>
```

Rebuild and restart after changing classpath resources so the updated files are copied into `target/classes`.

## Team Setup

Each teammate should:

1. Get a copy of the project.
2. Install JDK 21 and MySQL.
3. Create their local database and account.
4. Configure their environment variables.
5. Build and run the project.
6. Confirm `/api/health` returns `"status": "ok"`.

Git shares source files. Each teammate's MySQL records remain in their own database.

Use `sql/01_create_database.sql` when recreating the local database and application account. No application schema or sample records are included in this template.

## Git Ignore Rules

`.gitignore` excludes Maven output, local environment files, IDE settings, Java artifacts, and operating-system files. Keep database passwords and `.env` files out of Git.

## Development Status

The local frontend-to-Javalin-to-MySQL connection has been verified.

The following features remain to be implemented:

- Student and staff login
- Password hashing and verification
- Server-side role and report-ownership checks
- Input validation
- Laboratory and computer views
- Issue submission and status updates

Use the prepared starter during the hackathon only if permitted by the organizers' development rules.