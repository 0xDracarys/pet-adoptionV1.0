# pet-adoptionV1.0 — Bayzuban Animal Rescue

A pet adoption site built using the MERN stack: adopt a pet, put pets up for adoption, and browse rescue events. Admins can add and delete pets; users can view and adopt them.

![Bayzuban homepage](docs/screenshot.png)

## Stack

- React + TypeScript (Create React App), Tailwind CSS, MUI, Framer Motion
- Apollo Client / GraphQL API
- Node.js + Express + MongoDB (Mongoose) server in `server/`
- JWT auth with Redux Persist, Google login

## Run it

Frontend:

```bash
cd client
npm install
npm start
```

Backend: configure the environment variables listed in `README.MD` (MongoDB URI, JWT and crypto secrets, mail and Google OAuth credentials — use your own values, never commit real ones), then start the server in `server/`.
