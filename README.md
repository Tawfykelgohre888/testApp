# testApp

A REST API for a task application, built with Express and MongoDB. It handles users and admins, JWT authentication, image uploads and API documentation.

## What is in it

- Auth routes: sign up and sign in, with the password hashed by bcrypt and a JWT returned on success
- Task routes, split into admin and user operations
- Two models, `users` and `admin`, on top of mongoose
- Request validation with express-validator
- Image upload with multer, limited to png, jpg and jpeg, saved into `images/`
- Email sending with nodemailer
- Swagger UI at `/api-docs`, generated from `swagger.json`

## Stack

- Express 4, mongoose, mongodb
- JSON Web Tokens and bcryptjs
- multer, nodemailer, express-validator
- swagger-ui-express

## Setup

Create a `.env` file in the project root with your own values:

```
PORT=8080
JWT_SECRET=your_own_secret
MONGO_URL=your_mongodb_connection_string
```

Do not commit that file. If any credential has ever been pushed to this repository, rotate it.

## Run locally

```bash
npm install
npm start
```

The API then listens on the port from `.env`, and the docs are at `http://localhost:8080/api-docs`.

## Structure

```
app.js          entry point, middleware, swagger and database setup
routes/         auth and admin route definitions
controller/     request handlers and filters
models/         mongoose schemas
middlware/      custom middleware
util/           database connection
images/         uploaded images
swagger.json    OpenAPI document
```
