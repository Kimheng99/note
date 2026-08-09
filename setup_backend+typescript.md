# Basic Backend Setup with TypeScript + Express

This guide explains how to set up a basic backend server using **Node.js, Express.js, TypeScript, CORS, dotenv, bcrypt, Cloudinary, Multer, and JSON Web Token (JWT)**.

The goal is to create a simple backend that can later be extended with authentication, file uploads, image storage, Prisma, PostgreSQL, and other backend features.

---

## 1. Prerequisites

Make sure you have installed:

* [Node.js](https://nodejs.org/) — Latest LTS recommended
* npm — Comes with Node.js

Check your versions:

```bash
node -v
npm -v
```

---

## 2. Create the Project

Create a new folder for the backend:

```bash
mkdir server
cd server
```

Initialize a Node.js project:

```bash
npm init -y
```

This creates a `package.json` file.

The `package.json` contains information about the project, installed packages, and useful scripts.

---

## 3. Install Dependencies

### Production Dependencies

Install the main packages:

```bash
npm install express cors dotenv bcrypt cloudinary multer jsonwebtoken
```

These packages are used by the application when the server is running.

| Package        | Purpose                                                             |
| -------------- | ------------------------------------------------------------------- |
| `express`      | Web framework for creating the backend/API                          |
| `cors`         | Allows frontend and backend to communicate across different origins |
| `dotenv`       | Loads environment variables from `.env`                             |
| `bcrypt`       | Hashes passwords securely before storing them in the database       |
| `cloudinary`   | Uploads and manages images/files in Cloudinary cloud storage        |
| `multer`       | Handles file uploads sent through HTTP requests                     |
| `jsonwebtoken` | Creates and verifies JWT tokens for authentication                  |

### Development Dependencies

Install TypeScript and the tools needed for development:

```bash
npm install -D typescript tsx @types/node @types/express @types/cors @types/bcrypt @types/multer @types/jsonwebtoken nodemon
```

| Package               | Purpose                                             |
| --------------------- | --------------------------------------------------- |
| `typescript`          | TypeScript compiler                                 |
| `tsx`                 | Runs TypeScript files directly                      |
| `@types/node`         | TypeScript types for Node.js                        |
| `@types/express`      | TypeScript types for Express                        |
| `@types/cors`         | TypeScript types for CORS                           |
| `@types/bcrypt`       | TypeScript types for bcrypt                         |
| `@types/multer`       | TypeScript types for Multer                         |
| `@types/jsonwebtoken` | TypeScript types for jsonwebtoken                   |
| `nodemon`             | Automatically restarts the server when files change |

> **Note:** `ts-node` is not required in this setup because we use `tsx` to run TypeScript files.

---

## 4. What the New Libraries Will Be Used For

The new packages prepare the backend for common authentication and file-upload functionality.

### bcrypt

Used for password hashing.

For example:

```text
User enters:
password123

        ↓ bcrypt

$2b$10$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

You should **never store a user's plain-text password** in the database.

Later, you can use:

```ts
const hashedPassword = await bcrypt.hash(password, 10);
```

And when the user logs in:

```ts
const isMatch = await bcrypt.compare(password, hashedPassword);
```

---

### jsonwebtoken

Used to create authentication tokens.

For example:

```text
User logs in
     ↓
Check email + password
     ↓
Password is correct
     ↓
Create JWT
     ↓
Send JWT to client
```

Example:

```ts
const token = jwt.sign(
    { id: user.id },
    process.env.JWT_SECRET as string,
    { expiresIn: "30d" }
);
```

The frontend can then send the token with future requests.

---

### multer

Used to receive files from HTTP requests.

For example, when a user uploads a profile image:

```text
Frontend
   │
   │ image file
   ↓
Express
   │
   ↓
Multer
   │
   ↓
Backend receives file
```

Multer is commonly used with `multipart/form-data`.

---

### Cloudinary

Cloudinary can store uploaded images/files in the cloud.

A common flow is:

```text
Frontend
   │
   │ Upload image
   ↓
Express
   │
   ↓
Multer
   │
   ↓
Cloudinary
   │
   ↓
Image URL
   │
   ↓
Database
```

Usually, you store the **Cloudinary URL** in your database rather than storing the actual image binary in the database.

---

## 5. Configure TypeScript

Create a `tsconfig.json` file:

```bash
npx tsc --init
```

Replace the generated configuration with:

```json
{
    "compilerOptions": {
        "target": "ES2020",
        "module": "NodeNext",
        "moduleResolution": "NodeNext",
        "outDir": "./dist",
        "rootDir": "./",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true,
        "forceConsistentCasingInFileNames": true
    },
    "include": [
        "./**/*.ts"
    ],
    "exclude": [
        "node_modules",
        "dist"
    ]
}
```

### Important options

| Option                             | Purpose                                                   |
| ---------------------------------- | --------------------------------------------------------- |
| `target`                           | Determines the JavaScript version generated by TypeScript |
| `module`                           | Uses Node.js's modern module system                       |
| `moduleResolution`                 | Tells TypeScript how to find imported modules             |
| `outDir`                           | Folder where compiled JavaScript is generated             |
| `rootDir`                          | Root folder containing TypeScript source files            |
| `strict`                           | Enables strict TypeScript type checking                   |
| `esModuleInterop`                  | Makes importing CommonJS packages easier                  |
| `skipLibCheck`                     | Skips type checking of dependency declaration files       |
| `forceConsistentCasingInFileNames` | Prevents file-name casing problems                        |
| `include`                          | Specifies TypeScript files to compile                     |
| `exclude`                          | Prevents unnecessary folders from being compiled          |

---

## 6. Configure `package.json`

Open `package.json` and configure the scripts:

```json
{
    "name": "server",
    "version": "1.0.0",
    "type": "module",
    "scripts": {
        "start": "tsx server.ts",
        "server": "nodemon --exec tsx server.ts",
        "build": "tsc"
    }
}
```

### What does `"type": "module"` mean?

```json
"type": "module"
```

This tells Node.js that the project uses **ES Modules**.

Therefore, you can use:

```ts
import express from "express";
```

instead of:

```js
const express = require("express");
```

Because the TypeScript configuration uses:

```json
"module": "NodeNext"
```

the `"type": "module"` setting is important for this setup.

---

## 7. Create `.env`

Create a `.env` file in the project root.

At this stage, you can configure:

```env
PORT=3000

JWT_SECRET=your_secret_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

These values should be kept private.

> **Important:** Never upload `.env` to GitHub if it contains passwords, API keys, JWT secrets, database URLs, or other sensitive information.

Create a `.gitignore` file:

```gitignore
node_modules/
dist/
.env
```

---

## 8. Create the Server

Create:

```text
server.ts
```

Add:

```ts
import "dotenv/config";
import express, { Request, Response } from "express";
import cors from "cors";

const app = express();

// Middleware
app.use(cors());
app.use(express.json());

const port = process.env.PORT || 3000;

// Test route
app.get("/", (req: Request, res: Response) => {
    res.send("Server is Live!");
});

// Start server
app.listen(port, () => {
    console.log(`Server is running at http://localhost:${port}`);
});
```

### What this server does

The server provides a simple endpoint:

```text
GET /
```

When you visit:

```text
http://localhost:3000/
```

the server responds:

```text
Server is Live!
```

---

## 9. Project Structure

At this point, your project can look like this:

```text
server/
├── node_modules/
├── .env
├── .gitignore
├── package-lock.json
├── package.json
├── server.ts
└── tsconfig.json
```

After running the build command, a `dist` folder will be created:

```text
server/
├── dist/
│   └── server.js
├── node_modules/
├── .env
├── .gitignore
├── package-lock.json
├── package.json
├── server.ts
└── tsconfig.json
```

---

## 10. Run the Development Server

Use:

```bash
npm run server
```

You should see:

```text
Server is running at http://localhost:3000
```

Open your browser:

```text
http://localhost:3000
```

You should see:

```text
Server is Live!
```

### Why use `npm run server`?

The command runs:

```bash
nodemon --exec tsx server.ts
```

`nodemon` watches your files.

When you modify `server.ts`, the server automatically restarts.

```text
Edit server.ts
      ↓
Nodemon detects change
      ↓
Server restarts
      ↓
Changes are available
```

This is useful during development.

---

## 11. Start Without Nodemon

You can also run:

```bash
npm start
```

This runs:

```bash
tsx server.ts
```

The server starts normally, but it does **not automatically restart** when you change your code.

---

## 12. Build the TypeScript Project

When you want to compile TypeScript into JavaScript:

```bash
npm run build
```

This runs:

```bash
tsc
```

TypeScript will compile:

```text
server.ts
```

into:

```text
dist/server.js
```

The flow is:

```text
TypeScript
   │
   │ npm run build
   ↓
TypeScript Compiler
   │
   ↓
JavaScript
   │
   ↓
dist/server.js
```

---

## 13. Development vs Build

Use these commands depending on what you are doing:

| Command          | Purpose                            |
| ---------------- | ---------------------------------- |
| `npm run server` | Development with automatic restart |
| `npm start`      | Run the TypeScript server directly |
| `npm run build`  | Compile TypeScript into JavaScript |

Recommended workflow:

```text
During development
        ↓
npm run server

When checking the build
        ↓
npm run build
```

---

## 14. Final Setup

Your basic TypeScript backend now has:

### Core backend

* Node.js
* Express.js
* TypeScript
* CORS
* dotenv

### Authentication

* bcrypt
* jsonwebtoken

### File/Image Upload

* Multer
* Cloudinary

### Development

* Nodemon
* TSX
* TypeScript type definitions

### Scripts

* Development server
* Normal server start
* TypeScript build

The basic architecture is:

```text
                    Client / Frontend
                           │
                           │ HTTP Request
                           ↓
                  ┌─────────────────┐
                  │ Express Server  │
                  └────────┬────────┘
                           │
                      Middleware
                           │
            ┌──────────────┼──────────────┐
            ↓              ↓              ↓
          Routes       Authentication   Upload
            │              │              │
            ↓              ↓              ↓
      Controllers       JWT/Bcrypt      Multer
            │                             │
            ↓                             ↓
        Services                      Cloudinary
            │                             │
            └──────────────┬──────────────┘
                           ↓
                        Database
                           │
                           ↓
                    HTTP Response
                           │
                           ↓
                    Client / Frontend
```

This setup provides the foundation for adding:

* Routes
* Controllers
* Services
* Authentication
* JWT middleware
* Password hashing
* File uploads
* Cloudinary image storage
* Prisma
* PostgreSQL
* Validation
* Error handling
* Database models
* Protected routes

---

## 15. Installation Commands — Final Version

For this project, your installation commands are:

### Production dependencies

```bash
npm install express cors dotenv bcrypt cloudinary multer jsonwebtoken
```

### Development dependencies

```bash
npm install -D typescript tsx @types/node @types/express @types/cors @types/bcrypt @types/multer @types/jsonwebtoken nodemon
```

You do **not** need to install `ts-node` because `tsx` is being used to execute your TypeScript files.
