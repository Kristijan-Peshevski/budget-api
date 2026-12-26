# Budget application

## Run the frontend, API, and MySQL with Docker Compose

Clone `budget-api` and `budget-ui` into sibling directories. From the
`budget-api` directory, create a local `.env` file containing:

```dotenv
MYSQL_ROOT_PASSWORD=choose-a-local-root-password
MYSQL_DATABASE=budgetapi
MYSQL_USER=budget
MYSQL_PASSWORD=choose-a-local-database-password
JWT_SECRET_KEY=replace-with-a-generated-base64-key
```

Generate a 256-bit Base64 JWT key in Windows PowerShell:

```powershell
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$bytes = New-Object byte[] 32
$rng.GetBytes($bytes)
[Convert]::ToBase64String($bytes)
$rng.Dispose()
```

Put the generated value in `.env`, then start the full stack:

```powershell
docker compose up --build
```

Open the frontend at `http://localhost:8081`. The API is available at
`http://localhost:8080`; MySQL is available locally on port `3307` by default,
and its data is kept in the named `mysql_data` volume.
The credentials and JWT key are local development settings: do not commit
`.env` or reuse these values for a deployed environment.

To stop the containers while keeping database data, run
`docker compose down`. To remove the database volume as well, run
`docker compose down --volumes`; this permanently deletes the saved local
database contents.

## Paginated list endpoints

The existing unpaged endpoints remain available:

- `GET /api/contracts`
- `GET /api/invoices`

Paged endpoints accept zero-based `page`, `size` (capped at 100), and optional
`search` query parameters:

- `GET /api/contracts/paged?page=0&size=10&search=cloud`
- `GET /api/invoices/paged?page=0&size=10&search=cloud`

Each paged response contains `content`, `page`, `size`, `totalElements`,
`totalPages`, `first`, and `last`.

