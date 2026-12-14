# Symbi Events

A college full-stack course project (2022): a small social site for the Symbiosis campus where students sign in and share posts. Live at https://symbi-events.web.app/.

## What it does

- Sign up and sign in with email, using Firebase Authentication.
- A feed of posts, newest first, kept up to date live from a Firestore database.
- Write and publish a post from the feed.
- Sidebar and widgets built with Material UI; state kept in Redux.

Built with React 17, Redux, Firebase 8 (auth, database, hosting).

## What I would do differently

- Update the old dependencies before anyone reuses it.

## Run it

```sh
yarn install
yarn start
```
You need your own Firebase project: put its web settings in `src/firebase.js`.
