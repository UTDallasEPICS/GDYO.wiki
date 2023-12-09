# EAS Build

## 1. Link to an existing Expo project

### Prerequisites

Prerequisite: `eas-cli` npm package
```
cd ./client
npm i -D eas-cli
```

### Command

`npx eas init --id=<project_id>`

- To find the project id, go to your organization or personal space.

- Then, look for the right project and copy the id.

<img width="1662" alt="Screenshot 2023-09-25 at 9 58 36 PM" src="https://github.com/UTDallasEPICS/GDYO/assets/55064969/8dbe94bc-ef57-4562-98d3-ac4f064a33b6">

## 2. Create/Push a fresh build from local to EAS cloud

To create a fresh build, follow the instructions on this page for the correct device or simulator:

https://docs.expo.dev/develop/development-builds/create-a-build/

**NOTE:** Use the right build profile in `eas.json` file. There are two main profiles our team uses. The first one is `development` for any platform except the IOS Simulator. The second one is `ios-simulator` which is specifically for the IOS Simulator.

## 3. Use existing build

To pull an existing development build from the cloud for emulator/simulator, you can run:

`eas build:run -p ios`

or 

`eas build:run -p android`

Then, you choose the right build that you want to download on your emulator/simulator.

## 4. EAS update (Optional)

https://docs.expo.dev/eas-update/how-it-works/

# Local Build

## Create a fresh local build

A local build is built right on your computer, not EAS cloud.

https://docs.expo.dev/guides/local-app-development/


