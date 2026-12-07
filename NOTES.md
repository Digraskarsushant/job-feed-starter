# Notes

- **What broke:** `min_years` used `nums[-1]` (rejecting `"0-2 yrs"` and `"1-3 years"`), `normalize_city` failed on non-lowercase city aliases, and `dedupe` used case-sensitive raw `(company, title, city)` keys that missed uppercase/alias duplicates.
- **What changed:** Updated `min_years` to take the minimum extracted number, `normalize_city` to lowercase/collapse whitespace before alias lookup, and `dedupe` to normalize company, title, and city. Added `search(jobs, city=None, role_contains=None, fresher_only=True)` sorted newest-first in `jobfeed/feed.py`, `GET /jobs` in `app.py`, and a mobile-first page in `index.html`.
- **What was thrown away:** Discarded `nums[-1]` indexing and raw case-sensitive dedupe keys; avoided frontend build tooling or extra frameworks in favor of one zero-build `index.html`.
