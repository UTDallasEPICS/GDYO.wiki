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
1. `cd ./server`
2. `npm install`: Install dependencies (`postinstall` script will automatically run after this and initialize all default environment variables)
3. `npm run dev`: Run the server in development mode
4. Copy/Remember the auto-generated `ngrok url`

## Run front-end (mobile app)

Assuming currently at root directory:
1. `cd ./client`
2. `npm install`: Install dependencies (`postinstall` script will automatically run after this and initialize all default environment variables)
3. Paste/Fill the `ngrok url` into the value for `EXPO_PUBLIC_API_URL`
4. Run the right build strategy (EAS build or Local build) to see the app. See [the doc](https://github.com/UTDallasEPICS/GDYO/wiki/EAS-Build-vs.-Local-Build) for more information.

# What's next?

You can read more about the tech stack and explanations inside Wiki docs named `[Overview]`.