# mpa-mern-test-01-api

mpa mern test 01 api is an application containing JavaScript. The checked-in dependency manifests use Express, MongoDB via Mongoose. Source modules cover `user`, `users`.

## Repository layout

- `models/` — 1 tracked file(s); source examples: `models/user.js`.
- `routes/` — 1 tracked file(s); source examples: `routes/users.js`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/mpa-mern-test-01-api.git
cd mpa-mern-test-01-api
```

### Node package: `package.json`

Use Node.js and npm (14.x declared in the manifest).

```sh
npm install
```

- `npm run dev` — runs the declared `dev` script (`nodemon`).
- `npm run start` — runs the declared `start` script (`node index.js`).
- The package test script is a placeholder and exits with an error; it does not run an automated test suite.

## Configuration

The application declares `dotenv`. Review environment-variable references in the source and supply your own local values before starting it. Keep credentials out of Git; do not reuse committed credentials.

## Source entry points

- [index.js](index.js)
- [models/user.js](models/user.js)
- [routes/users.js](routes/users.js)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.
