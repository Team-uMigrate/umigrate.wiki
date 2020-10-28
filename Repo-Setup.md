# Summary
This document is for setting up the umigrate repository on your local machine for development and testing.

# Applications to Install
In order to work on the uMigrate project, you will need to install the following applications:
1. Git 2: Used for source control and integration with GitHub. Find the version to download for your OS [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Python 3.6 (preferred) or 3.7: Used to run the Django API. Find the 3.6 version to download for your OS [here](https://www.python.org/downloads/release/python-368/) or 3.7 version [here](https://www.python.org/downloads/release/python-378/). Note that python 3.8 or greater will NOT work with one of the python package we use, so use either 3.6 or 3.7.
3. Node 12: Used to run the React website and React Native mobile app. Find the version to download for your OS [here](https://nodejs.org/en/).
4. Redis (optional): Used for web socket features of the API, but is not required to use the HTTP features of the API. You can find the Windows version to download [here](https://github.com/microsoftarchive/redis/releases) (please get the latest version, not pre-release). For MAC OS X, run the following command `brew install redis` in your terminal.

# Clone the repo
If you are using the terminal, navigate to the directory (folder) where you want to put the umigrate repo (use the `ls` command to see current directories you can enter and use the `cd DIRECTORY_NAME` command to enter a directory). You can also create a directory with the `mkdir DIRECTORY_NAME` command. Once you have reached the directory, run the command `git clone https://github.com/Team-uMigrate/umigrate.git` in your terminal.

# Setup
## API
1. Open the terminal of your choice and navigate to the 'umigrate/api/src/' folder.
2. To create a python virtual environment that contains all of the packages needed to run the API, run the command `py -3.6 -m venv env` in your terminal if using Windows, or `python3.6 -m venv env` if using Linux or Mac. You can replace the '3.6' with '3.7' if you are using python 3.7.
3. To activate the virtual environment on a Windows computer, run the command `.\env\Scripts\activate` in the Windows command prompt or `source env\Scripts\activate` in any Bash terminal. If you are on a Linux or Mac computer, run the command `source env\bin\activate` in your terminal. If successful, you will see the text '(env)' to the left of the command line in the terminal.
4. To install all of the python packages specified in the requirements.txt to your virtual environment, run the command `pip install -r requirements.txt` in your terminal.
5. (optional) Redis setup: Open Task manager > click Details tab and scroll till you find "redis-server.exe". Right click on "redis-server.exe" and click "End Process". Try again it should work now.

## Website
1. Open the terminal of your choice and navigate to the 'umigrate/website/src/' folder.
2. To install the node modules listed in the package.json, run the command `npm i` or `npm install` in your terminal.

## Mobile
1. Open the terminal of your choice and navigate to the 'umigrate/mobile/src/' folder.
2. Sign up for Expo.io [here](https://expo.io/signup) in order to get access to Expo servers for local testing.
3. To install the expo-cli to your global version of node, run the command `npm i expo-cli -g` or `npm install expo-cli -g` in your terminal.
4. To install the node modules listed in the package.json, run the command `npm i` or `npm install` in your terminal.
