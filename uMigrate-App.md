# Summary
This guide is for setting up and using the uMigrate app.

# Using the app
Coming soon!


# Running the app locally.
Follow the following steps to get the App running locally on your machine.

## Applications to install
1. Git 2: Used for source control and integration with GitHub. Find the version to download for your OS [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Node 14.16: Used to run the Expo server. Find the version to download for your OS [here](https://nodejs.org/download/release/v14.16.1/).
3. Expo Client: Used to run the mobile app on your phone. Download it from the App Store [here](https://apps.apple.com/ca/app/expo-client/id982107779) or Play Store [here](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=en_CA&gl=US).

## Clone the repo
1. In the terminal of your choice, navigate to the directory you want to put the umigrate project in.
2. Clone the repo by running the command `git clone https://github.com/Team-uMigrate/umigrate.git`.

## Setup
1. In the terminal of your choice, navigate to the umigrate project, then navigate to the umigrate/app/src/ directory.
2. Install the Expo CLI globally by running the command `npm install expo-cli -g`.
3. Sign up for expo [here](https://expo.io/signup).
4. Log into Expo through your terminal by running the command `expo login -u USERNAME_OR_EMAIL -p PASSWORD`

## Update packages
1. In the terminal of your choice, navigate to the umigrate project, then navigate to the umigrate/app/src/ directory.
2. Update the packages by running the command `npm install`.

## Run the mobile app
1. In the terminal of your choice, navigate to the umigrate project, then navigate to the umigrate/app/src/ directory.
2. Start the Expo server by running the command `npm start`. The server will open a new tab in your browser.
3. Open the Expo Client on your phone and scan the QR code displayed in the browser or terminal. The uMigrate app will open on your phone through Expo.


# Developing the app locally
The following are some things to keep in mind when developing locally.

## Recommended editors
The app team uses either Visual Studio Code (free) or WebStorm (free for students). You can download Visual Studio Code [here](https://code.visualstudio.com/download). You can download WebStorm [here](https://www.jetbrains.com/webstorm/download/).

## Visual Studio Code extensions
Prettier - Code Formater: esbenp.prettier-vscode
ESLint: dbaeumer.vscode-eslint
React Native Tools: msjsdiag.vscode-react-native
Visual Studio IntelliCode: visualstudioexptteam.vscodeintellicode
JavaScript (ES6) code snippets: xabikos.javascriptsnippets
npm: eg2.vscode-npm-script
npm Intellisense: christian-kohler.npm-intellisense
Path Intellisense: christian-kohler.path-intellisense

## Opening the app project
Always open the app project from the umigrate/app/src/ directory to avoid namespacing issues.

## Adding new packages
To add new packages, run the command `npm install -s PACKAGE_NAME`. If the package is a development-only dependency, run the command `npm install -D PACKAGE_NAME` instead.

## Running tests
To run all unit tests, run the command `npm test`. The test results will appear in the running terminal.

## Formatting
To format all files, run the command `npm run format:unix`.


# Tutorials
React: https://www.linkedin.com/learning/react-js-essential-training
React Native: https://www.linkedin.com/learning/learning-react-native
