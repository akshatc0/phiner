# Phiner - Personal Finance App

A progressive web app for personal finance management built with React, TypeScript, and shadcn/ui.

## Prerequisites

Before running this project, make sure you have the following installed:

- Node.js (version 16 or higher)
- npm or yarn package manager

## Installation

1. Install Node.js from [nodejs.org](https://nodejs.org/) if you haven't already.

2. Install dependencies:
   ```bash
   npm install
   ```

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
You will also see any lint errors in the console.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

## Project Structure

```
src/
├── components/
│   └── ui/           # shadcn/ui components
│       ├── button.tsx
│       ├── card.tsx
│       └── sign-in-1.tsx
├── lib/
│   └── utils.ts      # Utility functions
├── App.tsx           # Main app component
├── LoginPage.tsx     # Login page component
├── index.tsx         # React entry point
└── index.css         # Global styles with Tailwind
```

## Features

- **Modern UI**: Built with shadcn/ui components and Tailwind CSS
- **TypeScript**: Full type safety throughout the application
- **Responsive Design**: Works on desktop and mobile devices
- **Progressive Web App**: Can be installed on user devices
- **Authentication Ready**: Login form with multiple provider options

## Tech Stack

- React 18
- TypeScript
- Tailwind CSS
- shadcn/ui
- Lucide React (icons)
- Radix UI primitives

## Development

The project uses:
- **shadcn/ui** for consistent, accessible UI components
- **Tailwind CSS** for styling
- **TypeScript** for type safety
- **Path mapping** with `@/` prefix for clean imports

## Next Steps

1. Implement authentication logic
2. Add form validation
3. Create additional pages (dashboard, transactions, etc.)
4. Add state management (Redux, Zustand, or Context API)
5. Implement PWA features (service worker, manifest)
6. Add data persistence

