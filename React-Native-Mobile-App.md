# Summary
This document will explain how the React Native mobile app works and how it is used in the uMigrate project. Please read and follow the instructions in the [Repo Setup](https://github.com/Team-uMigrate/umigrate/wiki/Repo-Setup) document before running any commands in this document.

# Recommended IDE
The preferred IDE for developing the mobile app is WebStorm, which is free for students. It has extremely useful tools that will help when working on the mobile app, such as great debugging tools, automatic formatting with Prettier, Git and GitHub integration, and more. You can download it [here](https://www.jetbrains.com/webstorm/).

# Opening the mobile source code
When opening the mobile source code, ensure you are opening the 'umigrate/mobile/src/' folder instead of the top-level 'umigrate' folder of the project. This will prevent any reference issues in your IDE/text-editor.

# NPM commands
## Install
To install the node modules listed in package.json, run the command `npm i` or `npm install` in your terminal. Always run this command whenever there has been any changes to package.json.

## Start
To run an Expo development server on your computer, run the command `npm start` in your terminal. This development server will build the javascript bundle that will be downloaded by your phone. To download the bundle, scan the QR code that appears on the server with the expo client app on your mobile device. Saving any changes to the code on your computer will cause the server to rebuild and will cause the expo client app to redownload and reload with the new changes.

## Test
To run all the tests for the mobile app, run the command `npm test` in your terminal.

## Installing new dependencies
To install new node modules for the mobile app, run the command `npm i DEPENDENCY_NAME -s` or `npm install DEPENDENCY_NAME -s` in your terminal. This will add the new module to package.json and will add it's dependencies to package-lock.json. To install a module as a dev-only dependencies, change `-s` to be `-D`.

# React-Native tutorials
For more information, check out https://reactnative.dev/docs/getting-started. To learn React-Native, check out https://www.linkedin.com/learning/learning-react-native?u=55034593.

# Main folders
Inside the umigrate/website/src/ folder, there are 4 more folders: components, contexts, navigators, and utils.

## Components
The components/ folder is where all components that are not contexts or navigators are placed. Components are used to render the HTML that appears on the DOM. This includes pages, containers, headers, etc.

## Contexts
The contexts/ folder is where all context and context provider components are placed. Contexts are used to handle state that is globally scoped (more specifically, scoped within the context provider component) and allows for many components to share state.

## Navigators
The navigators/ folder is where all navigator components are placed. These include tab navigators and screen navigators that will handle the navigation between multiple screens.

## Utils
The utils/ folder is where all utilities are placed. Utilities are not components and are used to help handle the logic that is used in other parts of the mobile app. The most noticeable utilility is endpoints.js, which handles the logic for making API calls the the umigrate API.
