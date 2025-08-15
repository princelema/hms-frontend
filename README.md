# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

**HMS-Frontend**
A modern, scalable, and role-based Hospital Management System frontend built with ReactJS, Bootstrap, and Vite.

**Tech Stack**
ReactJS — UI components
Bootstrap — Styling & responsive layout
Vite — Super-fast dev server & build tool
Context API — App-wide state management
Axios — API requests
React Router v6 — Routing & role-based navigation
Modular folder structure — Clean & maintainable code
Role-based access control — Different layouts & routes per user role
API Integration — Connects with backend for data

**Project Structure**
HMS-frontend/
├── public/                    # Static assets (favicon, index.html)
├── src/
│   ├── assets/                # Images, fonts, icons
│   ├── components/            # Reusable UI components (Navbar, Sidebar, Loader)
│   ├── layouts/               # Role-specific layouts (AdminLayout, StaffLayout)
│   ├── modules/               # Feature-based modules (auth, patients, staff, billing...)
│   ├── context/               # Context API providers (Auth, Theme, Toast)
│   ├── hooks/                 # Custom React hooks (useAuth, useToast, useFetch)
│   ├── router/                # Route components & role-based route guards
│   ├── services/              # Axios config & API service functions
│   ├── styles/                # Global CSS and Bootstrap overrides
│   ├── App.jsx                # Root app component
│   └── main.jsx               # Vite entry point
├── .env                      # Environment variables (API keys, backend URLs)
├── package.json              # Dependencies & scripts
└── README.md                 # This file


 **Features**
User Authentication — Login, registration, password reset flows
Role-based Access — Admins, doctors, nurses get different views & controls
Modular Pages — Separate folders for patients, staff, appointments, billing, pharmacy, admissions, surgery, settings, analytics, etc.
Global State Management — Uses Context API for auth status, theme, and toast notifications
API Integration — Axios handles all backend communication with interceptors for tokens
Routing — React Router v6 with private and role-based route guards
Responsive UI — Bootstrap powered, mobile-first design
Reusable Components — Buttons, forms, navbar, sidebar, loader, pagination, etc.

**Getting Started**
Prerequisites
Node.js v16+
npm or yarn


**Install dependencies**
npm install
# or
yarn install


**Environment Setup**
Create a .env file in the root and add your backend API URL and keys:
VITE_API_BASE_URL=https://your-backend-api.com/api
VITE_API_KEY=your_api_key_here


**Run Dev Server**
npm run dev
# or
yarn dev
Open http://localhost:5173 to see your app in action.


**Build for Production**
npm run build
# or
yarn build


**Code Highlights**
Context Providers manage auth, theming, and global notifications
ProtectedRoute.jsx and RoleBasedRoute.jsx components handle route access control
Modular API service files (e.g., patientService.js, staffService.js) abstract API calls
Layout components wrap pages based on user role (AdminLayout, StaffLayout, AuthLayout)
Custom hooks like useAuth and useFetch improve code reuse and readability


**Contributing**
Feel free to open issues or PRs if you wanna improve the project. Keep it clean and modular.