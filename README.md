# Product Management (React front end)

A React single-page app for managing a personal product catalogue: users sign up, log in, then add, list and update products (id, name, cost, company). It is a front end only and expects a separate REST API on `http://localhost:8080`, which is not included in this repo.

## Features
- Sign up and log in
- Home page with user details and a logout action
- Add a product, view your products, edit a product
- Bootstrap 5 responsive styling

## Tech stack
| Area | Tools |
|---|---|
| UI | React 18, Create React App (react-scripts 5.0.1), Bootstrap 5, react-icons |
| Routing | react-router-dom v6 |
| HTTP | axios |
| Tests | React Testing Library (only the default CRA test exists) |
| CI / deploy | GitHub Actions (SonarQube scan + build), gh-pages |

## Project structure
```
src/
  App.js                 routes
  components/Index/      User (landing), Login, Signup
  components/Home/       Home, Headerbar, UserDetails, AddProduct,
                         ProductDetails, UpdateProduct, Logout
public/                  CRA HTML template and icons
.github/workflows/       build.yml
```

## Backend API expected
The code calls these endpoints on `http://localhost:8080` (hard-coded in the components):

| Method | Path | Used for |
|---|---|---|
| POST | `/user` | sign up |
| POST | `/login` | log in |
| POST | `/getdetails` | fetch user details |
| POST | `/addproduct` | called at signup |
| PUT | `/addnewproduct` | add a product |
| GET | `/productdetails/{email}` | list a user's products |
| PUT | `/updateproduct` | update a product |

The logged-in user's email (and the product being edited) is kept in `localStorage`.

## Setup and run
```
npm install
npm start          # http://localhost:3000, needs the API on :8080
npm run build      # production build
npm test
npm run deploy     # publish build/ to GitHub Pages via gh-pages
```

## Configuration
No environment variables are used. The API base URL is hard-coded; the CI workflow reads the secrets `SONAR_TOKEN` and `SONAR_HOST_URL`.

## Known limitations
- No backend in this repo, so the app does not work standalone.
- API URL is hard-coded to localhost; login state is just an email in `localStorage` (no tokens).
- Router `basename` in `App.js` contains a stray line break, and tests are only the CRA boilerplate.
- `src.zip` (a source archive) is committed to the repo.
