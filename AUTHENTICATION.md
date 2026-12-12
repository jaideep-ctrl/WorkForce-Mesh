# WorkForce Mesh authentication

## What is included

- First-run administrator creation at `/setup`. It is automatically disabled after the first account exists.
- Sign-in at `/login` and sign-out at `/logout`.
- SQLite user storage at `data/users.db`.
- Passwords are stored as Werkzeug password hashes; plaintext passwords are never written to the database.
- Flask's signed session cookie stores the authenticated user ID and username. The cookie is HttpOnly and SameSite=Lax.
- All application routes other than login, first-run setup, health, and static assets require an authenticated session.
- Mutating requests require a CSRF token. Dashboard JavaScript sends it in the `X-CSRF-Token` header.

## Run locally

Install the existing dependencies:

```powershell
python -m pip install -r requirements.txt
```

Start the app:

```powershell
python app.py
```

Open `http://127.0.0.1:5000`. On first launch, create the administrator account. Use a unique password of at least 12 characters. Later visits show the login page.

The SQLite database is created automatically in the `data` directory. Back it up securely; it contains password hashes and user records.

## Deployment settings

Set a long, random `FLASK_SECRET_KEY` in the hosting environment. Never commit it to GitHub. When serving the site over HTTPS, set `COOKIE_SECURE=1` so browsers send the session cookie only over HTTPS.

Example PowerShell (local development only):

```powershell
$env:FLASK_SECRET_KEY = "replace-with-a-long-random-secret"
python app.py
```

For production, use HTTPS, a secret manager/environment variables, and a persistent protected data volume for `data/users.db`. Do not use the development fallback secret in a multi-worker production deployment.

## Important scope

This adds a single local administrator account model suitable for the current prototype. It does not yet provide public registration, password reset, email verification, roles, or multi-tenant access control. Add those before using it with real employee or business data.
