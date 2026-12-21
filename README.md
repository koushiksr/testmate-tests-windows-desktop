# testmate-tests-windows-desktop

Dedicated, independent **Testmate** test suite repository for **Windows Desktop apps (pytest + pywinauto)**.

- Source application repositories stay read-only and untouched.
- Each Testmate run commits approved tests under `tests/<product_id>/` on branch `testmate/<product_id>/<run_id>` and opens a Pull Request for QA review before merging to `main`.
- Run metadata and framework/stack tags are recorded in `tests/<product_id>/TESTMATE_META.json`.
