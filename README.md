# Ubuntu Desktop — Web Desktop Simulation

Ubuntu Desktop is a browser-based desktop-style interface built with Next.js. It recreates desktop interaction patterns inside a web application, using movable UI elements and client-side state.

**Repository:** https://github.com/Maruf51/ubuntu-desktop  
**Live demo:** https://ubuntu-desktop-blue.vercel.app

## Features

- Desktop-inspired browser interface.
- Movable/resizable interface elements using React Moveable.
- Client-side state management with Zustand.
- Context menus, dropdowns, popovers, sliders, and switches built with Radix UI.
- Responsive styling and reusable interface components.

This is a web simulation, not a bootable Ubuntu operating system or a replacement for a Linux desktop environment.

## Tech stack

- Next.js 15 App Router
- React 18 and TypeScript
- Tailwind CSS 3
- Zustand for client-side state
- React Moveable for interactive positioning
- Radix UI primitives
- Lucide React and React Icons

## Getting started

Requirements: Node.js and npm.

```bash
git clone https://github.com/Maruf51/ubuntu-desktop.git
cd ubuntu-desktop
npm install
npm run dev
```

Open http://localhost:3000.

## Scripts

```bash
npm run dev    # Start local development
npm run build  # Build for production
npm start      # Run the production server
npm run lint   # Run the configured lint script
```

## Project structure

```text
app/
  page.tsx       Main desktop experience
  layout.tsx     Root application layout
  globals.css    Global styles
components/      Reusable desktop UI and windows
public/          Static assets
```

## Deployment

The project can be deployed as a Next.js application on Vercel or another compatible host. Test interactive desktop behavior on touch and desktop devices after deployment.

## License

No license is specified in the repository. Contact the repository owner before redistributing or reusing this code.
