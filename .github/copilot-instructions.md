# MineShield project instructions

- Keep the application in Flask and SQLite unless the task explicitly asks for a migration.
- Use parameterized SQL for database queries; never store or display account passwords in plaintext.
- Keep state-changing routes protected by the existing CSRF check and role decorators.
- Validate form data on the server, even when HTML fields also use browser validation.
- Preserve the existing Russian interface and the current project structure.
- Add focused tests for behavior changes in `Mineshield/tests/test_mineshield.py`.
- Run the tests from `Mineshield` with `py -m pytest`; do not launch the web server as a substitute for tests.
- Do not commit `.env` files, local SQLite databases, or generated Python cache files.
