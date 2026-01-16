# Flyfagquiz - Digital Learning Platform for Aviation Students

En ny SvelteKit digital verktøy for Flyfag (Part 66), hvor du finner oppgaver, quiz, filmer, bilder, klasseromspresentasjoner og interaktive Threlte-komponenter. Alt du trenger for å bestå flyfag-eksamener.

A new SvelteKit digital tool for Aviation/Aircraft Maintenance (Part 66), where you'll find tasks, quizzes, videos, images, classroom presentations, and interactive Threlte components. Everything you need to pass aviation exams.

## Features

- 📝 **Quiz & Practice Questions** - Norway's largest collection of aviation practice exercises
- 🎥 **Video Content** - Integrated YouTube educational videos
- 🖼️ **Images & Diagrams** - Visual learning materials
- 📊 **Classroom Presentations** - Ready-to-use presentation materials
- 🛩️ **Interactive 3D Components** - Flight deck orientation with Threlte/Three.js
- 📚 **17 Modules** - Complete coverage of Part 66 modules (M1-M17)

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- PocketBase instance (for backend data)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/luftfart/flyfag-quiz.git
cd flyfag-quiz
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
```

Edit `.env` and set your PocketBase URL:
```env
PUBLIC_PB_URL=http://127.0.0.1:8090
```

### Development

Start the development server:

```bash
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

The application will be available at `http://localhost:5173/`

### Building

To create a production version of your app:

```bash
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://kit.svelte.dev/docs/adapters) for your target environment.

## Project Structure

- `/src/routes` - SvelteKit routes and pages
  - `/m[nr]` - Module pages (M1-M17)
  - `/flightdeck` - Interactive flight deck orientation
  - `/game` - Quiz game interface
- `/src/lib` - Reusable components and utilities
  - `/components` - UI components
  - `/utils` - Helper functions and API integrations
- `/static` - Static assets

## Part 66 Modules

1. M1 - Matematikk (Mathematics)
2. M2 - Fysikk (Physics)
3. M3 - Elektrolære (Electrical Fundamentals)
4. M4 - Elektronikklære (Electronic Fundamentals)
5. M5 - Digitalteknikk (Digital Techniques)
6. M6 - Materiallære (Materials and Hardware)
7. M7 - Vedlikeholdsteknikk (Maintenance Practices)
8. M8 - Aerodynamikk (Aerodynamics)
9. M9 - Human Factors
10. M10 - Lover og bestemmelser (Aviation Legislation)
11. M11 - Luftfartøylære (Aerodynamics, Structures and Systems)
12. M12 - HASS (Helicopter Aerodynamics, Structures and Systems)
13. M13 - LASS (Aircraft Aerodynamics, Structures and Systems)
14. M14 - Motorfremdrift (Propulsion)
15. M15 - GASS (Gas Turbine Engine)
16. M16 - Stempelmotor (Piston Engine)
17. M17 - Propeller

## Technology Stack

- **Frontend Framework**: SvelteKit
- **3D Graphics**: Threlte + Three.js
- **UI Components**: Carbon Components Svelte
- **Styling**: Tailwind CSS
- **Backend**: PocketBase
- **State Management**: Svelte Stores + XState

## Contributing

For flymekaniker-lærlinger og P147-studenter som ønsker å bidra, ta kontakt!

(For aircraft mechanic apprentices and P147 students who want to contribute, get in touch!)


## TODO
TODO implement alternatives options:
- manual:
- generation: https://js.langchain.com/v0.1/docs/integrations/chat/ollama_functions/ 
    * approval from admin
- sentiment: algorithm