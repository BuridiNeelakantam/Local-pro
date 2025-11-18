# Copilot Instructions for LocalPro

Welcome to the LocalPro codebase! This document provides essential guidelines for AI coding agents to be productive in this project. Follow these instructions to understand the architecture, workflows, and conventions specific to LocalPro.

---

## Project Overview
LocalPro is a modern web application connecting users with daily wage workers. It features real-time search, location-based results, worker profiles, and an admin dashboard for managing platform content. The frontend is built with React, Vite, and TypeScript, while the backend (optional) uses Node.js/Express and MongoDB/Firebase.

---

## Architecture

### Key Components
1. **Frontend**
   - **Pages** (`pages/`): Contains top-level pages like `HomePage`, `AdminDashboard`, and `AdminLogin`.
   - **Components** (`components/`): Reusable UI components such as `SearchBar`, `WorkerCard`, and `Toast`.
   - **Admin Features** (`admin/`): Admin-specific pages like `DashboardPage` and `WorkerFormPage`.
   - **Context** (`context/`): Manages global state, e.g., `AuthContext` for authentication, `ToastContext` for notifications.
   - **Utilities** (`utils/`): Helper functions, e.g., `workerService.ts` for worker-related operations.

2. **Backend (Optional)**
   - Node.js/Express server with MongoDB or Firebase for data storage.
   - JWT-based authentication.

3. **Data Flow**
   - Context API is used for global state management.
   - Services (`services/`) handle API calls and external integrations.
   - Mock data (`data/mockData.ts`) is used for development.

---

## Developer Workflows

### Build and Run
- Install dependencies: `npm install`
- Start the development server: `npm run dev`
- Build for production: `npm run build`
- Preview production build: `npm run preview`

### Testing
- No explicit testing framework is set up. Add tests as needed.

### Debugging
- Use browser developer tools for frontend debugging.
- Add `console.log` statements or use breakpoints in VS Code.

---

## Project-Specific Conventions

### TypeScript
- Use strict typing for all components and functions.
- Define shared types in `types.ts`.

### Styling
- Tailwind CSS is used for styling. Follow the utility-first approach.
- Use responsive classes (`sm:`, `md:`, `lg:`) for mobile-first design.

### Component Patterns
- Functional components with hooks (e.g., `useState`, `useEffect`).
- Context API for global state (e.g., `AuthContext`).
- Separate reusable components into `components/`.

### Admin Dashboard
- Admin credentials for development:
  - **Email**: `email@gmail.com`
  - **Password**: `Password@123`
- Admin pages are located in `admin/`.

---

## Integration Points

### External Dependencies
- **Geolocation Services**: Used for location-based worker matching.
- **AI Recommendations**: Logic for ranking workers.
- **Optional Backend**: Node.js/Express with MongoDB or Firebase.

### Cross-Component Communication
- Use Context API for shared state (e.g., `AuthContext` for authentication).
- Pass props between parent and child components for localized state.

---

## Examples

### Adding a New Component
1. Create the component in `components/`.
2. Use Tailwind CSS for styling.
3. Export and import the component where needed.

### Adding a New Page
1. Create the page in `pages/`.
2. Use existing layouts (e.g., `AdminLayout`) for consistency.
3. Add routing in `App.tsx`.

---

For further questions, refer to the `README.md` or ask for clarification.