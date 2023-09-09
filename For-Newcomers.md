# Technologies needed

- VS Code (for auto linting and formatting)
- Docker (Virtual Machine for hosting local database)
- TablePlus (Recommended tool for viewing/editing database)
- WSL2 (Recommended for Windows users)

# How to setup and use VS Code

## Install extensions

- "Prettier - Code formatter" by Prettier
- "ESLint" by Microsoft
- "Prisma" by Prisma

# Run servers

## Run back-end

Assuming currently at root directory:
1. cd ./server
2. npm run env: Create .env file (if not exist) for environment variables
3. npm install: Install dependencies
4. npm run dev: Run the server in development mode

## Run front-end (mobile app)

Assuming currently at root directory:
1. cd ./client
2. npm install: Install dependencies
3. npm run start: Run server to serve mobile app
4. Install the Expo Go app
5. Scan the QR code

**Note:** Alternatively, for steps 3 to 5, you can run `npm run web` instead. Expo will launch the mobile UI on your computer website.

# What's next?

You can read more about the tech stack and explanations inside Wiki docs named `[Overview]`.