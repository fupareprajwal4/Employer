# Nextora Backend

Spring Boot REST API for the Nextora job application tracker.

## Stack
- Java 17
- Spring Boot
- Spring Security with JWT authentication
- Spring Data JPA
- MySQL
- Maven

## Run locally
1. Install JDK 17 and MySQL 8.
2. Create a MySQL database named `jobtrack_db` (or configure another database).
3. Configure the environment variables listed below.
4. From this directory, run `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).

## Required environment configuration
Set these values in your local environment or IDE run configuration. Do not commit real credentials.

- `DB_URL` — JDBC URL, e.g. `jdbc:mysql://localhost:3306/jobtrack_db?createDatabaseIfNotExist=true`
- `DB_USERNAME` — MySQL username
- `DB_PASSWORD` — MySQL password
- `JWT_SECRET` — long, random signing secret
- `GOOGLE_OAUTH_CLIENT_ID` — Google OAuth client ID, if Gmail OAuth is configured
- `GOOGLE_OAUTH_CLIENT_SECRET` — Google OAuth client secret
- `GOOGLE_OAUTH_REDIRECT_URI` — OAuth callback URL
- `GMAIL_TOKEN_ENCRYPTION_KEY` — key used to encrypt stored Gmail tokens

See `src/main/resources/application.properties.example` for the property mapping.

## API overview
- `POST /api/auth/register` — register
- `POST /api/auth/login` — login
- `/api/jobs` — authenticated job application endpoints
- `/api/jobs/dashboard` — dashboard summary

## Security notes
- Keep real secrets in environment variables or a secret manager.
- Never commit `application.properties`, local environment files, database passwords, JWT signing secrets, or OAuth client secrets.
- Replace any credentials that may have been shared in an earlier archive.
- Review CORS origins before deployment.

## Project status
This source is uploaded for version control; a fresh Maven build and full end-to-end verification have not been performed as part of this upload.
