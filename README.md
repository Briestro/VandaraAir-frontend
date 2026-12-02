# Vandara Air

> *Wander Farther with Vandara*

Frontend for **Vandara Air**, a flight booking web app. Travelers can search flights, book seats with passenger details, and manage their bookings, while admins manage airports, flights, aircraft, schedules, and users from a dashboard.

This app connects to the [Vandara Air API](https://github.com/Briestro/VandaraAir-backend).

## Tech Stack

- **Vue 3** (Composition API)
- **Vite** for development and builds
- **Vue Router** with route guards for admin pages
- **Pinia** for state management
- **Axios** for API requests
- **Bootstrap 5**, **Bootstrap Icons**, and custom CSS
- **Notyf** for toast notifications

## Features

### Travelers
- Register and log in
- Browse airports and flights
- Search flights by origin, destination, and maximum price
- Book a flight and add passenger details
- View and manage your bookings

### Admins
- Dashboard for managing airports, flights, aircraft, flight instances, and users
- Create, update, and delete records
- Promote users to admin

### General
- Role-based routing that keeps admin pages protected
- Loading indicator and toast feedback for every request
- Responsive layout for desktop and mobile
- Custom 404 page

## Design

The brand uses a warm, travel-inspired palette: Burnt Sienna `#A0522B` and Oasis Blue `#4682B4`, with Sand `#F4A460` and Gold `#FFD700` accents, set in **Montserrat** and **Poppins**.

## Getting Started

### Prerequisites

- Node.js 20.19 or later
- A running instance of the Vandara Air API

### Installation

```bash
git clone https://github.com/Briestro/VandaraAir-frontend.git
cd VandaraAir-frontend
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
VITE_FLIGHT_BOOKING_APP=http://localhost:4000
```

Set this to the base URL of your Vandara Air API, with no trailing slash. Vite reads it at build time, so restart the dev server or rebuild after changing it.

### Run

```bash
npm run dev
```

The app runs at `http://localhost:5173`.

### Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

```
├── src/
│   ├── assets/         # Global and per-page styles
│   ├── components/     # Navbar, flight and airport views, admin screens, auth forms
│   ├── pages/          # Booking, booking details, passengers, error page
│   ├── router/         # Routes and admin navigation guard
│   ├── stores/         # Pinia stores (global state, loading)
│   ├── api.js          # Axios instance with auth token interceptor
│   └── main.js
├── vercel.json         # SPA rewrite rule for Vercel
└── vite.config.js
```

## Deployment

Hosted on **Vercel**, with the API on **Render** and the database on **MongoDB Atlas**. Set `VITE_FLIGHT_BOOKING_APP` in the Vercel project settings to the API URL. The `vercel.json` rewrite lets direct links and page refreshes work with Vue Router.

## Team

Built as a four-person bootcamp group project.

- Jesiah A. Catindig
- Daimler Chrysler N. Lumbera
- Brian Kelly V. Roque
- Nathaniel B. Rosell

Design mockups: [Figma](https://www.figma.com/design/zb4Q34s315kIQKOonr2Gth/Vandara-Air-Wireframe-and-Mockup?node-id=0-1)
