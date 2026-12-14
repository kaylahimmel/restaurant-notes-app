# TODO List for Restaurant Notes App

## Phase 1: Project Setup (Complete)

- [x] Initialize React project with TypeScript + Vite
- [x] Set up project structure and folders
- [x] Install core dependencies: React, TypeScript, Vite, TanStack Router
- [x] Configure linting (ESLint + Prettier)
- [x] Set up Jest and React Testing Library
- [x] Write unit tests for components (Button, Link, Input, Profile, Review, Image)
- [x] Configure GitHub Actions CI/CD pipeline
- [x] Set up Firebase Auth (client config + auth helpers)
- [x] Create AuthContext (user state + loading)
- [x] Build Auth page (login/register forms with Firebase Auth)
- [x] Add route protection — redirect unauthenticated users to `/auth`

## Phase 2: State Management & Data Model

- [x] Choose and install state management library (Jotai or Zustand)
- [ ] Set up global store for restaurant search results and current restaurant
- [ ] Add Firebase Firestore to the Firebase client (`src/lib/firebase/client.ts`)
- [ ] Design and document the Firestore data model:
  - [ ] `users/{uid}` — user profile info
  - [ ] `reviews/{reviewId}` — review fields: `restaurantId`, `restaurantName`, `userId`, `rating`, `notes`, `visitDate`

## Phase 3: Routing & Navigation

- [ ] Add all missing routes to `routeTree.ts`: `/search`, `/restaurant/:id`, `/reviews`, `/review/:id`
- [ ] Add auth guard (`beforeLoad` redirect) to all new protected routes
- [ ] Build out Dashboard UI with navigation links to Search and My Reviews pages

## Phase 4: Search & Google APIs

- [ ] Obtain and configure a Google Places API key (add to `.env`)
- [ ] Install the Google Maps JS API loader (`@googlemaps/js-api-loader` or similar)
- [ ] Build Search page UI: search input field + results list
- [ ] Integrate Google Places Text Search or Autocomplete to query restaurants
- [ ] Display search results (name, address, preview rating)
- [ ] On result click, navigate to the Restaurant page passing the `place_id`
- [ ] Handle loading and error states for all API calls

## Phase 5: Restaurant Page

- [ ] Fix broken `Restaurant.tsx` — remove invalid `navigate.call.name` usage
- [ ] Accept `place_id` as a URL route param
- [ ] Fetch restaurant details from the Google Places Details API using `place_id`
- [ ] Fetch the current user's reviews for this restaurant from Firestore
- [ ] Display restaurant info (name, address, phone, website, Google rating)
- [ ] Display the user's existing notes/reviews for this restaurant
- [ ] Add a "Write a review" button linking to the review form

## Phase 6: Review CRUD

- [ ] Build a review form component (star rating, notes textarea, date visited)
- [ ] **Create**: save a new review document to Firestore on form submit
- [ ] **Read**: fetch and display all reviews for a given restaurant from Firestore
- [ ] Build Reviews page: list all reviews written by the current user
- [ ] Build ReviewDetail page: show the full text of a single review
- [ ] **Update**: allow editing an existing review and saving changes to Firestore
- [ ] **Delete**: confirm dialog + delete a review document from Firestore
- [ ] Add loading states and error handling for all Firestore operations

## Phase 7: Error Monitoring

- [ ] Install and configure Sentry (`@sentry/react`)
- [ ] Initialize Sentry in `main.tsx` using a DSN stored in an environment variable
- [ ] Wrap the app in a Sentry error boundary
- [ ] Verify that errors are captured in the Sentry dashboard

## Phase 8: Testing

- [ ] Install and configure MSW (Mock Service Worker)
- [ ] Write integration tests for the auth flow (login, register, logout, redirect)
- [ ] Write integration tests for search (mock Google Places API responses)
- [ ] Write integration tests for review CRUD (mock Firestore responses)
- [ ] Install and configure Cypress for end-to-end testing
- [ ] Write E2E tests for the core user flow: sign up → search → view restaurant → write review → view review
- [ ] Achieve ≥80% test coverage for critical components and flows

## Phase 9: Polish & Performance

- [ ] Audit and finalize responsive design across all pages
- [ ] Add loading skeletons or spinners for all async states
- [ ] Optimize bundle size with code splitting and lazy-loaded routes
- [ ] Conduct user testing and gather feedback
- [ ] Fix bugs and polish UI/UX based on feedback

## Phase 10: Deployment

- [ ] Choose deployment platform (Vercel is recommended for Vite SPAs)
- [ ] Configure all production environment variables (Firebase, Google API key, Sentry DSN)
- [ ] Deploy to production
- [ ] Verify auth, search, and Firestore all work correctly in production
- [ ] Monitor the application post-deployment using Sentry
