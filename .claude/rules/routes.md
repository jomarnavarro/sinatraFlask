---
paths:
  - "application.py"
---

All routes that accept an ID must use <int:song_number> in the route decorator.  All POST routes must check request.method == 'POST' explicitly.  Never use session['user_id'] without first checking if it exists.