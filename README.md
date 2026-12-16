# VibeMeet
Find Your Vibe, Find Your People.

Local development build. Do not deploy publicly. See [progress and gaps](PROGRESS.md) and [API](docs/API.md).

## Open the existing workspace
Visit http://127.0.0.1:5174 and select Log in. The ignored demo.local.txt contains two generated local credentials, one per line. Use sample_Alex and sample_Sam in separate browser sessions to chat. Alex has a friendship request from fictional Maya. Do not publish the file or reuse the passwords. The other three fictional profiles have no password. Sample portraits come from Unsplash, with photo IDs in frontend/public. Review usage rights before launch.

## New installation on Windows
Use Python 3.12 and Node 24. From VibeMeet in PowerShell run the following once on a clean checkout. Skip environment creation and seeding on the existing installation.

```powershell
python -m venv .venv
$py = (Resolve-Path .\.venv\Scripts\python.exe).Path
& $py -m pip install -r backend/requirements.txt
& $py -c "import secrets;open('.env','x').write('DEBUG=1\nSECRET_KEY='+secrets.token_urlsafe(64))"
Set-Location backend
& $py manage.py migrate
& $py manage.py shell -c "import demo"
& $py manage.py createsuperuser
Set-Location ../frontend
npm.cmd ci
```

If python is unavailable here, the existing .venv already works. The bootstrap interpreter used was under $HOME\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe.

## Start or restart
Use separate PowerShell terminals from VibeMeet. Stop existing servers with Ctrl+C before reusing ports.

```powershell
Set-Location backend
../.venv/Scripts/python manage.py runserver 127.0.0.1:8712
```

```powershell
Set-Location frontend
npm.cmd run dev -- --host 127.0.0.1 --port 5174
```

Use the URL printed by Vite. Registration and password reset codes appear in the Django terminal. Use a real email backend before any shared environment. Account age is calculated from a self-declared birth date. REQUIRE_REVIEW=1 gates social actions on staff verification. Staff can set Verified and review reports at http://127.0.0.1:8712/api/admin/ after creating a superuser. Assign Django group permissions for moderators. Disable Active to suspend access. Use /admin on the frontend with a superuser for counts. Superusers created without a profile should navigate directly there.

## Testing
From VibeMeet run

```powershell
Set-Location backend
../.venv/Scripts/python manage.py check
../.venv/Scripts/python manage.py test
Set-Location ../frontend
npm.cmd test
npm.cmd run build
```

## Services and deployment preparation
SQLite and in-memory Channels work with one process. To use local Docker MySQL and Redis add MYSQL_PASSWORD with a unique random value and REDIS_URL=redis://127.0.0.1:6379/0 to .env at project root. Run docker compose up -d, install mysqlclient using .venv/Scripts/python -m pip install mysqlclient and migrate the new database after MySQL starts. Existing data stays in SQLite. Use a separate development database for tests with permission to create a test database. Add GROQ_API_KEY to .env to enable explicit prompt submissions. Restart Django after changing settings.

For staging use a clean database without demo data. Set DEBUG=0, a new SECRET_KEY and HOSTS containing only your domain. Configure SMTP, shared throttling, private photo delivery, secure token storage and a trusted HTTPS proxy before exposure. Serve frontend/dist with SPA fallback. Route /api/ and /ws to Daphne running config.asgi:application with WebSocket upgrades, original host and a trusted secure scheme. Configure Django proxy SSL handling only behind a proxy that strips spoofed headers. Serve Django admin static files separately after setting STATIC_ROOT and running collectstatic. Run manage.py check --deploy, perform backups and restore tests, review logs for private data and resolve the release blockers in PROGRESS.md.
