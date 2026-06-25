# Student Database (SQL)

SQL scripts for a student management database: schema creation, seed data,
queries, and a stored procedure. Designed to pair with the
[student-management-dotnet](https://github.com/KalyaniHari/student-management-dotnet)
application.

## Contents

| Script | Purpose |
|--------|---------|
| `Database_CreationScript.sql` | Create the database and tables |
| `dbo_LOGIN.sql` | `LOGIN` table |
| `dbo_Subjects.sql` | `Subjects` table |
| `dbo_StudentSubject.sql` | `StudentSubject` (enrollment) table |
| `InsertScript.sql` | Seed/sample data |
| `SelectScripts.sql` | Example queries |
| `Login.sql` | Login-related queries |
| `stp_GetStudentSubject.sql` | Stored procedure: get a student's subjects |

## Usage

Run the scripts against SQL Server (e.g. via SQL Server Management Studio),
starting with `Database_CreationScript.sql`, then the table scripts, then
`InsertScript.sql`.

## License

Released under the [MIT License](LICENSE).
