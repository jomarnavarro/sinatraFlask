---
paths:
  - "db_helpers.py"
---

All SQL must use parameterized queries (the ? placeholder), Never use f=strings or .format() for SQL.  The global conn is a singleton;  do not close it unless the app is shutting down.