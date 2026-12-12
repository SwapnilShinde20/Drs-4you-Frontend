# Drs-4you Frontend

A responsive React frontend for the Drs-4you healthcare platform. It presents medical services, specialists, blogs, company information, contact options, appointment requests, and patient-login entry points.

## Technology stack

- React 19
- React Router DOM 7
- Vite 6
- Tailwind CSS 3
- Axios
- Framer Motion
- React Icons / Remix Icon
- React Paginate
- Jodit React

## Features

- Landing page with healthcare benefits, specialist highlights, testimonials, FAQs, and footer
- Service and specialty directory with paginated cards
- Specialty detail pages with rich medical content
- Specialist directory and doctor profile pages
- Blog listing, search/filter controls, pagination, and article detail routing
- About and contact pages
- Appointment and consultation request forms
- Patient login page
- Google Maps, WhatsApp, social-media, phone, and external telehealth links
- Responsive desktop and mobile navigation

## Routes

| Route | Page |
| --- | --- |
| `/` | Home |
| `/services` | Medical specialties |
| `/Category/:category` | Specialty details |
| `/specialist` | Specialist directory |
| `/doctor/:id` | Specialist profile |
| `/about` | About Drs-4you |
| `/blogs` | Blog listing |
| `/blog/:id` | Blog details |
| `/contact-us` | Contact page |
| `/login` | Login page |

The router is configured in `src/main.jsx`. Browser route rewriting is configured in `vercel.json` for deployment on Vercel.

## Project structure

```text
Frontend/
├── public/
├── src/
│   ├── assets/
│   │   ├── Fonts/
│   │   └── Images/
│   ├── components/
│   │   ├── Header/
│   │   ├── HeroSection/
│   │   ├── AppointmentForm/
│   │   ├── ContactForm/
│   │   ├── Specialities/
│   │   ├── Specialist/
│   │   └── ...
│   ├── Hooks/
│   │   └── useFetch.js
│   ├── Pages/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .env
├── index.html
├── package.json
├── tailwind.config.js
├── vite.config.js
└── vercel.json
```

## Prerequisites

- Node.js 18 or newer is recommended
- npm

## Installation and local development

```powershell
cd Frontend
npm install
npm run dev
```

Vite will print the local development URL, normally `http://localhost:5173`.

## Available scripts

```powershell
npm run dev      # Start the Vite development server
npm run build    # Create a production build in dist/
npm run preview  # Preview the production build locally
npm run lint     # Run ESLint
```

## Environment configuration

Create or update `Frontend/.env`:

```dotenv
VITE_BACKEND_URL=http://localhost:8000
```

The backend URL is supplied as `VITE_BACKEND_URL`; keep backend URLs out of source control if they contain private endpoints or credentials. The current hero implementation also contains a direct local Strapi request to `http://localhost:1337/api/home`, and `useFetch.js` can be used for future API-backed data.

## Form submissions and external services

Appointment, welcome, and contact forms submit form data to a Google Apps Script endpoint with the target sheet specified through `sheetName`. The integration uses `application/x-www-form-urlencoded` data.

The application also links to:

- Softlink International telehealth for patient login and appointment booking
- WhatsApp
- Social-media profiles
- A Google Maps embed

## Data handling

Most page content is currently defined locally in React components:

- Services and specialties are in the specialty page components
- Specialist profiles are in the specialist page components
- Blogs are in the blog page component
- Reusable page sections are split into components under `src/components`

Before production use, replace placeholder/local data and verify that the current external links and Google Apps Script endpoint are intended for the live deployment.
