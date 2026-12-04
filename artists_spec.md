# Spec: public `/artists` page

Status: draft. Nothing has been implemented.

## 1. Context and goal
The app can list songs but not artists. Add a public, paginated page at `/artists` showing each artist's image, name, nationality and song titles, with each title linking to `/songs/<id>`.

## 2. Constraints
- No changes to the `sinatra.db` schema or data. It is not deleted or recreated.
- Project rules still apply: parameterized SQL with `?`, no f-strings or `.format()` for SQL, and the global connection is not closed (`.claude/rules/db.md`).

## 3. Non-goals
- Artist detail pages (`/artists/<id>`).
- Creating, editing or deleting artists.
- Search, filtering or sort controls.
- Fixing the bugs in `BUGS.md`.

## 4. Behavior
- Public; no login required.
- 10 artists per page, sorted by name ignoring case, then by id. Songs are sorted by title.
- `?page=N` selects the page. A missing, non-numeric or below-1 value shows page 1. A value past the end shows the last page.
- Previous and Next links appear only when there is such a page.
- An artist with no songs is listed with "No songs yet".
- An empty `img_url` renders no image.
- With no artists, the page shows "No artists yet".

## 5. Design
Follows the `add-route` skill and the existing `/songs` flow.

**`db_helpers.py`**
- `count_artists()` returns the number of artists.
- `fetch_artists_with_songs(limit, offset)` pages over artists, not joined rows:

  ```sql
  SELECT a.id AS artist_id, a.name, a.nationality, a.img_url,
         s.id AS song_id, s.title
  FROM (SELECT * FROM artist ORDER BY name COLLATE NOCASE, id LIMIT ? OFFSET ?) a
  LEFT JOIN songs s ON s.artist_id = a.id
  ORDER BY a.name COLLATE NOCASE, a.id, s.title COLLATE NOCASE
  ```

  It groups rows by `artist_id` into `{name, nationality, img_url, songs: [{id, title}]}`.
- `COLLATE NOCASE` is SQLite-only. If the migration in `db_migration.md` goes ahead, this ordering must change.

**`application.py`**
- Add `list_artists` at `GET /artists`, next to `list_songs`.
- Read the page with `request.args.get('page', 1, type=int)`, then clamp it to `1..total_pages` (at least 1).

**`templates/artists.html`** (new): extends `layout.html`, reuses the cards in `templates/songs.html`, adds the Previous and Next links.

**`templates/layout.html`**: add an "Artists" link after "Songs" in all three navbar branches.

**`tests/test_artists.py`** and an empty root `conftest.py` (new): `monkeypatch` `db_helpers.c` with a cursor on a seeded in-memory database. `pytest` is installed separately if missing.

## 6. Acceptance criteria
Automated (`pytest`, run from the repo root):
- [ ] `/artists` returns 200 when logged out.
- [ ] With 11 artists, page 1 shows the first 10 in name order and page 2 shows the 11th.
- [ ] An artist with several songs appears once, with a link for each song.
- [ ] An artist with no songs is listed with "No songs yet".
- [ ] `?page=abc` and `?page=0` show page 1; `?page=999` shows the last page.
- [ ] An empty artist table shows "No artists yet".

Manual:
- [ ] With the app running (`flask --app application run`), `/artists` shows the current artists.
- [ ] Song links open the matching song, and the navbar link works logged out and logged in.
- [ ] `git status` shows `sinatra.db` unchanged.
