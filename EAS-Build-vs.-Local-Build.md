# What is Development Build?

You can read more here: https://docs.expo.dev/develop/development-builds/introduction/

To run an Expo project, you need to use an environment app called Expo Go. It can be downloaded on both IOS and Android devices.

Expo Go does not support custom native code (either on IOS or Android environments). However, some packages mess with the native code. Sometimes after you install a package, you will see errors when running the project even though you've not changed any code yet. That's when you know the package uses custom native code.

To use custom native code and varied packages, you need a custom Expo Go environment called Development Build. Development Build has two different flows: EAS Build Flow vs Local Build Flow.

With EAS Build, you can create a custom Expo Go environment directly on EAS Cloud and share the environment with your team.

With Local Build, you can create a custom Expo Go environment directly on your computer but cannot share it with your team.

See below for more details about each flow.

# EAS Build Flow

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

# Local Build Flow

## Create a fresh local build

A local build is built right on your computer, not EAS cloud.

https://docs.expo.dev/guides/local-app-development/

# Which one to use: EAS Build or Local Build?

Honestly, it depends on your team's taste. 

EAS Build helps unify Expo builds across the whole team. In other words, one person on the team can push a build based on a certain Git commit to EAS Cloud. Then, anyone on the team can just pull that build to their local machines and run it. The drawback is that when pushing the build, it takes around 8-10 minutes to finish since the default plan on EAS Cloud is Free Plan.

Local Build uses the local machine processing power to build the app. A person can build the mobile app (both IOS and Android profiles) directly on the local computer. It will take only around 4-5 minutes to finish. However, the completed build cannot be shared with anyone else, which can be inconvenient.

**Suggestion**: You might want to use both. Build locally to test new packages fast. Then, after the Git commit/feature is settled, make a build on EAS Cloud so your teammates can also use it.