# Summary
This document is for setting up the uMigrate repository on your local machine for development and testing.

# Applications to Install
In order to work on the uMigrate project, you will need to install the following applications:
1. Git 2: Used for source control and integration with GitHub. Find the version to download for your OS [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Python 3.6 (preferred) or 3.7: Used to run the Django API. Find the 3.6 version to download for your OS [here](https://www.python.org/downloads/release/python-368/) or 3.7 version [here](https://www.python.org/downloads/release/python-378/). Note that python 3.8 or greater will NOT work with one of the python package we use, so use either 3.6 or 3.7.
3. Node 12: Used to run the React website and React Native mobile app. Find the version to download for your OS [here](https://nodejs.org/en/).
4. Redis (optional): Used for web socket features of the API, but is not required to use the HTTP features of the API. You can find the Windows version to download [here](https://github.com/microsoftarchive/redis/releases) (please get the latest version, not pre-release). For MAC OS X, run the following command `brew install redis` in your terminal.

# Clone the repo
If you are using the terminal, navigate to the directory you want to clone the umigrate repo to (use the `ls` command to see current directories you can enter and use the `cd DIRECTORY_NAME` command to enter directories). Once you have reached the directory, run the command `git clone https://github.com/Team-uMigrate/umigrate.git` in your terminal. 

# API Setup
Once you have installed the appropriate version of python and the repo has been cloned to your local machine, follow these steps to configure the API.
1. Using VS Code, open the folder 'umigrate/api/src' instead of opening the top-level folder 'umigrate'.
2. Open up the VS Code Terminal and select the shell of your choice.
3. To create a python virtual environment to maintain all of the packages you need to run the API, run the command `py -3.6 -m venv env` in your terminal if using Windows, or `python3.6 -m venv env` if using Linux or Mac. You can replace the '3.6' with '3.7' if you are using python 3.7.
4. To activate the virtual environment on a Windows computer, run the command `.\env\Scripts\activate` in the Windows command prompt or `source env\Scripts\activate` in any Bash terminal. If you are on a Linux or Mac computer, run the command `source env\bin\activate` in your terminal. If sucessful, you will see the text '(env)' to the left of the command line in the terminal.
5. To install all of the python packages specified in the requirements.txt to your virtual environment, run the command `pip install -r requirements.txt` in your terminal.

# Website Setup
1. Using VS Code, open the folder 'umigrate/website/src' instead of opening the top-level folder 'umigrate'.
2. Open up the VS Code Terminal and select the shell of your choice.
3. To install the node modules listed in the package.json, run the command `npm i` in your terminal.

# Mobile Setup
1. Using VS Code, open the folder 'umigrate/mobile/src' instead of opening the top-level folder 'umigrate'.
2. Open up the VS Code Terminal and select the shell of your choice.
3. Sign up for Expo.io [here](https://expo.io/signup) in order to get access to Expo servers for local testing.
4. To install the expo-cli, run the command `npm i expo-cli -g` in your terminal.
5. To install the node modules listed in the package.json, run the command `npm i` in your terminal.
