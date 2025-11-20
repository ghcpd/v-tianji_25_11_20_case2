# Frontend Platform – Technical Notes

## Overview
This project uses a modular architecture.

Tech stack:
- React 18
- Vite
- react-router
- i18n (custom)
- State: Zustand + Jotai
- Auth: MSAL-browser
- SSR support (experimental)
- Micro-frontend container

## Folder Structure
src/
  app/
    App.tsx
    routes.ts
  pages/
  modules/
    user/
    dashboard/
  i18n/
  auth/
  runtime/

## Runtime Description
There is a runtime layer that:
- loads feature modules
- registers routes
- initializes i18n dictionary
- may set up MSAL instance

## Routing
Routes are declared in `routes.ts`:

export const routes = [
  { path: '/', component: 'Home' },
  { path: '/dash', module: 'dashboard' }
];

Router is created with:

createBrowserRouter(routes)

Server-side routing not documented

## i18n
i18n.init({
  locale: 'en',
  fallback: 'en',
  messages: {}
})

## Auth (MSAL-browser)
Auth layer wraps the router.
Login may redirect the entire app.
Silent login should work.

## Micro-frontend
Modules under /modules/ are loaded at runtime.
Modules have "exposes" field.
Dynamic import may be used.

## SSR
SSR uses Vite SSR.
Runtime init may need to run twice.
