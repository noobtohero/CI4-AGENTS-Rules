# Database

- Schema changes are made only through migrations. Do not modify the database manually when a migration can be used.
- Never edit a migration that has already run. Create a new migration instead.
- Code must work on both production (MySQL) and local dev (SQLite). Use Query Builder. No engine-specific SQL.
- Foreign key behavior must stay consistent between MySQL and SQLite.
- Define foreign keys for relationships between tables.
- Avoid data duplication unless justified by performance requirements.
- Use transactions for multi-step write operations.
- Never concatenate user input into SQL.
- Every Model must define `$allowedFields`.
- Do not run `migrate:refresh`, `migrate:rollback`, `db:seed` or any destructive command unless explicitly asked.
