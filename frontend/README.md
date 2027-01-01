# Nextora — Next.js Frontend

A responsive job application tracking workspace built with Next.js 14, React 18, JavaScript, Tailwind CSS, Axios and Lucide icons.

## Requirements
- Node.js 18.17+ (Node.js 20 LTS recommended)
- npm
- Existing Nextora Spring Boot backend running at http://localhost:8080

## Run locally
1. Open this frontend folder in VS Code.
2. Run npm install.
3. Copy .env.local.example to .env.local.
4. Set NEXT_PUBLIC_API_BASE_URL=http://localhost:8080.
5. Run npm run dev and open http://localhost:3000.

## Backend integration
Expected endpoints include POST /api/auth/register, POST /api/auth/login, GET /api/jobs, GET /api/jobs/dashboard, and job CRUD endpoints.

## Notes
- JWT is stored in localStorage and sent as a Bearer token.
- Resume manager is a preview because resume APIs are not present.
- Gmail integration is not presented as connected because the backend OAuth flow is incomplete.
- Live backend integration and production build have not been verified in this package.
