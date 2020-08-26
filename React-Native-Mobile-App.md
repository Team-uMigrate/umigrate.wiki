# Summary
This document will explain how the React Native mobile app works and how it is used in the uMigrate project. Please read and follow the instructions in the [Repo Setup](https://github.com/Team-uMigrate/umigrate/wiki/Repo-Setup) document before running any commands in this document.

# Recommended IDE
The preferred IDE for developing the mobile app is WebStorm, which is free for students. It has extremely useful debugging tools that will help when working on the mobile app. You can download it [here](https://www.jetbrains.com/webstorm/).

# Opening the mobile source code
When opening the mobile source code, ensure you are opening the 'umigrate/mobile/src' folder instead of the top-level folder of the project. This will prevent any reference issues in your IDE/text-editor.

# Updating the node modules
To update the node modules, run the command `npm i` in your terminal to install any new or updated node modules. Always run this command if a new package has been added to the package.json file.

# Running the mobile app
To run the mobile app on your phone, run the command `npm start` in your terminal. This will create a development server on your computer, and will generate a QR code shown in your terminal. Scan the QR code with the camera in the Expo Client app, and the app will be loaded onto your phone and will begin to run. Saving any changes to the source code while the development server is running will cause the app to reload with the new changes.

# Connecting the mobile app to the API
It is preferred that for local development, you use the API running locally for accessing data that will be utilized by the mobile app. When running the mobile app, it will connect to the API located at localhost:8000. You can run the API in another terminal while the mobile app is running. Please read and follow the instructions in [Django API](https://github.com/Team-uMigrate/umigrate/wiki/Django-API) to get the API running locally.

# React-Native
The following is a brief overview of different features of React-Native. For more information, check out https://reactnative.dev/docs/getting-started. To learn React-Native, check out https://www.linkedin.com/learning/learning-react-native?u=55034593.

## Components
All elements rendered on a react-native mobile app are called components. Components can either be classes, where they have a render() function that returns react elements, or functions, where they return react elements. Class-based components have the advantage of being able to manage the state of the component as well as have access to lifecycle methods, without the need for react hooks. Functional components on the other hand are much simpler and cleaner to look at. It is recommended that if a component needs to manage a decent amount of state or it requires access to lifecycle methods, or both, then it should be a class-based component. Other, it should be a functional component.

## State
State is the data stored within a component. This data is defined by the code and can be modified during runtime. Whenever the state of a component changes, the component is rerendered. The state is lost once the component dismounts.

## Props
Props are pieces of information passed on by a component's parent. This data can be used by the component, but cannot be modified.
