# Registration and Login Page — Java Swing + SQL

![Java](https://img.shields.io/badge/Java-Swing-orange)
![MySQL](https://img.shields.io/badge/MySQL-JDBC-4479A1)
![Archived](https://img.shields.io/badge/status-archived-lightgrey)

A two-window Java Swing application with student registration and login backed by a
MySQL `account` table. Built as an early desktop/JDBC exercise.

> **Archived:** kept read-only as a learning reference.

---

## Features

- Registration form: first name, last name, username, password, email, mobile.
- Login form with username/password check against the database.
- JDBC with `PreparedStatement` for inserts and lookups.
- MySQL schema in `registrationscript.sql`.

## Tech stack

- Java Swing / AWT
- JDBC
- MySQL 8 (`com.mysql.cj.jdbc.Driver`)

## Database

```sql
CREATE DATABASE registration;
USE registration;

CREATE TABLE account (
  firstname VARCHAR(255) NOT NULL,
  lastname  VARCHAR(255) NOT NULL,
  username  VARCHAR(255) NOT NULL,
  password  VARCHAR(255),
  emailid   VARCHAR(255) NOT NULL,
  mobileno  VARCHAR(255) NOT NULL
);
```

## Run it

1. Create the database with `registrationscript.sql`.
2. Open `login.java` and `register.java` in your IDE.
3. Update the JDBC URL, user, and password.
4. Compile and run `login`.

```bash
javac login.java register.java
java login
```

## Repository contents

```
.
├── login.java               # login window
├── register.java            # registration window
└── registrationscript.sql   # schema
```

## Security note

The original code stored plain-text passwords in the database and a hardcoded MySQL
credential. The credential now comes from the `DB_PASSWORD` environment variable (or a
prompt dialog if unset), so nothing is baked into the source; the old password remains
in git history and should be rotated. Plain-text password storage is still not suitable
for real use — hash passwords if you revive this project.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)

## Note

Archived educational project. No further development is planned.
