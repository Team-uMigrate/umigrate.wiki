# Summary
This document is for setting up the uMigrate repository on your local machine for development and testing.

# Applications to Install
In order to work on the uMigrate project, you will need to install the following applications:
1. Git 2: Used for source control and integration with GitHub. Find the version to download for your OS [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
2. Python 3.6 (preferred) or 3.7: Used to run the Django API. Find the 3.6 version to download for your OS [here](https://www.python.org/downloads/release/python-368/) or 3.7 version [here](https://www.python.org/downloads/release/python-378/). Note that python 3.8 will NOT work with one of the python package we use, so use either 3.6 or 3.7.
3. Node 12: Used to run the React website. Find the version to download for your OS [here](https://nodejs.org/en/)
4. Redis (optional): Used by the messaging feature in the API, but is not required to use the other features of the API. You can find the Windows version to download [here](https://github.com/microsoftarchive/redis/releases) (please get the latest version, not pre-release!). For MAC OS X, run the following command `brew install redis` in your terminal.
5. Visual Studio Code (optional): You are free to use any IDE of your choice, but this repo setup guide will use VS Code for it's simplicity. Find the version to download for your OS [here](https://code.visualstudio.com/).
6. Python VS Code extension (if using VS Code): Add the Python extension by Microsoft to VS Code. You can get the extension [here](https://marketplace.visualstudio.com/items?itemName=ms-python.python) or by going to extensions and searching for "python".

# Clone the repo
Open VS Code in a new window and press the 'clone repository' button. If you do not see it, you can press ctrl-shift-p and type in 'clone' and you will see the Git Clone command. You will want to press the 'Clone from GitHub' button, which will ask you to connect VS Code to GitHub if you have not done so before. Follow the instructions presented to you. Once VS Code is connected to GitHub search for the 'Team-uMigrate/umigrate' repo and clone it to the folder of your choice. All of the source code from the repo will be downloaded to that folder. You may be prompted to open the folder, but you should not do it because you will open the project in the top-level directory, which is not desirable.

# API Setup
Once you have installed the appropriate version of python and the repo has been cloned to your local machine, follow these steps to configure the API.
1. Using VS Code, open the folder 'umigrate/api/src' instead of opening the top-level folder 'umigrate'.
2. Open up the VS Code Terminal and select the shell of your choice.
3. To create a python virtual environment to maintain all of the packages you need to run the API, run the command `py -3.6 -m venv env` in your terminal if using Windows, or `python3.6 -m venv env` if using Linux or Mac. You can replace the '3.6' with '3.7' if you are using python 3.7.
4. If prompted to select the created virtual environment as your python interpreter for this project, select it. If not prompted, you can press ctrl-shift-p and type 'interpreter', then click 'Python: Select Interpreter' and select the interpreter named 'env'.
5. Close the terminal and open it back up. Your virtual environment will be activated if you see (env) on the left of the command line.
6. To install all of the python packages specified in the requirements.txt to your virtual environment, run the command `pip install -r requirements.txt` in your terminal.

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
