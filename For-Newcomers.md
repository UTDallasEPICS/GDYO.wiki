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
3. 'docker compose up -d' (Run once for setup)
4. 'npx prisma migrate dev' (Run once for setup)
5. `npm run dev`: Run the server in development mode (requires ngrok setup)

## Run front-end (mobile app)

Assuming currently at root directory:
1. `cd ./client`
2. `npm install`: Install dependencies (`postinstall` script will automatically run after this and initialize all default environment variables)
3. Run the right build strategy (EAS build or Local build) to see the app. See [the doc](https://github.com/UTDallasEPICS/GDYO/wiki/EAS-Build-vs.-Local-Build) for more information.

## Alternative method (*Some SDKs/packages may be incompatible with Expo Go)
if you have trouble running the client and server (after doing npm install in both client/server and the prisma and docker commands in server):
1. `npm run start` in ./server instead
2. `npx expo start --tunnel` in ./client: use the Expo Go IOS/Android app in order to load the app.  
Make sure you switch to Expo Go by pressing the key 'S' in the console and then manually typing in the `exp://` URL because the QR code scanner may not work.

# What's next?

You can read more about the tech stack and explanations inside Wiki docs named `[Overview]`.