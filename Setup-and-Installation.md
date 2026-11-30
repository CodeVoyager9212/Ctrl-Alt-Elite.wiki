## Overview

This page provides instructions for setting up and running CareerConnect in a local development environment.

## 1. Prerequisites

Before installing CareerConnect, ensure that the following tools are installed:

- [Git](https://git-scm.com/)
- [Node.js and npm](https://nodejs.org/)
- A code editor, such as [Visual Studio Code](https://code.visualstudio.com/).
- Access to a configured Supabase project.

## 2. Clone the Repository

Open a terminal and execute the following commands:

```bash
git clone https://github.com/CodeVoyager9212/Ctrl-Alt-Elite.git
cd Ctrl-Alt-Elite
```

## 3. Install Dependencies

Install the required project dependencies:

```bash
npm ci
```

This installs the dependencies specified in the project's package lock file, ensuring a consistent development environment.

## 4. Configure Environment Variables

Create a `.env.local` file in the root directory of the project.

Refer to the `.env.example` file provided in the repository for the required environment variables.

Configure the Supabase project URL and publishable key to connect the frontend application to the backend.

For security reasons, sensitive credentials and private API keys must not be committed to the GitHub repository.

## 5. Configure the Backend

CareerConnect uses Supabase for authentication, database management, file storage, and backend functions.

When configuring a new Supabase environment:

1. Create a Supabase project.
2. Apply the database migrations located in the `supabase/` directory.
3. Configure the required authentication and storage services.
4. Configure and deploy the required backend functions.
5. Configure the necessary AI service credentials for AI-powered functionality.

If using an existing configured Supabase project, these steps may already have been completed.

## 6. Run the Application

Start the local development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access CareerConnect.

The application can then be used by registering or logging in as either a job seeker or a recruiter.

## 7. Testing and Quality Assurance

### Run Unit Tests

```bash
npm test
```

### Run ESLint

```bash
npm run lint
```

### Generate a Production Build

```bash
npm run build
```

Additional automated checks, including static analysis, are executed through GitHub Actions.

## 8. Production Deployment

CareerConnect is deployed through Vercel, with Supabase providing the hosted backend services.

Users can access the deployed application without installing the project locally.

**Live Application:** [CareerConnect](https://careerconnect-pied.vercel.app/)

## 9. Troubleshooting

| Problem | Suggested Solution |
| --- | --- |
| Dependencies fail to install | Verify that Node.js and npm are installed correctly. |
| Application fails to start | Ensure that all dependencies have been installed. |
| Supabase connection fails | Verify the environment variables and Supabase configuration. |
| Database operations fail | Ensure that the required database migrations have been applied. |
| AI features fail | Verify the backend function configuration and AI service credentials. |
| Production build fails | Review the terminal output and resolve the reported errors. |

---

[Back to Home](Home) | [System Architecture](System-Architecture) | [Core Features](Core-Features) | [AI Features](AI-Features)