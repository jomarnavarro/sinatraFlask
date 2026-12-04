# Known bugs

Found by reading `application.py` only; not reproduced by running the app. Line numbers refer to the file as of commit 1169d16.

## Security

- #TODO: No access control. `login_required` is imported but never used, so anyone can add or edit songs (lines 225, 271).
- #TODO: `/register-admin` is open to anyone, who can create an account of any `user_type`, including admin (lines 137-169).
- #TODO: `/like/<int:song_number>` changes data over GET, with no limit, so any link or crawler can trigger it (line 217).

## Functional

- #TODO: `delete_song` is unreachable because it has the same URL and method as `list_song_number` (lines 206, 310). When fixing, use POST and require authorization.
- #TODO: `/logout` reads `session["user_id"]` without checking it exists, raising `KeyError` when logged out (line 91). Breaks `.claude/rules/routes.md`.
- #TODO: `register_admin` passes `"/register-admin"` to `render_template` on validation errors; it should be `register_admin.html` (line 159).

## Conventions and minor

- #TODO: `register`, `register_admin`, `contact`, `create_song` and `edit_song` use a bare `else` for POST. `.claude/rules/routes.md` requires an explicit `request.method == 'POST'` check.
- #TODO: A missing password at login shows "You must provide a username" (line 62).
