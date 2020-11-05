# Summary
This document is for setting up the umigrate repository on your local machine. Please follow these instructions before following any other setup guides.

# Applications to Install
1. Git 2: Used for source control and integration with GitHub. Find the version to download for your OS [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Python 3.7: Used to run the Django API. Find the version to download for your OS [here](https://www.python.org/downloads/release/python-379/).
3. Node 14: Used to run the React website. Find the version to download for your OS [here](https://nodejs.org/en/).
4. Docker Desktop: Used to run the Redis in-memory data store and postgres database. Download the Windows version [here](https://hub.docker.com/editions/community/docker-ce-desktop-windows) or the Mac version [here](https://hub.docker.com/editions/community/docker-ce-desktop-mac). Check all checkboxes when installing. You will need to restart after installing. After restart, open Docker Desktop and it may ask you to install WSL 2. Follow the instructions to install WSL 2. You will need to restart after installing WSL 2. There is no Docker Desktop for Linux, but you can download the Docker Engine for Ubuntu Linux [here](https://docs.docker.com/engine/install/ubuntu/).

# Clone the repo
1. In the terminal of your choice, navigate to the directory you want to put the umigrate project in.
2. Clone the repo by running the command `git clone https://github.com/Team-uMigrate/umigrate.git`.

# API Setup
1. In the terminal of your choice, navigate to the umigrate project, then navigate to the umigrate/api/src/ directory.
2. Create a virtual environment by running the command `py -3.7 -m venv env` on Windows and `python3.7 -m venv env` on Mac or Linux.
3. Install the required packages by running the command `pip install -r requirements.txt`.
4. Download the Redis Docker Container image by running the command `docker pull redis`.
5. Download the Postgres Docker Container image by running the command `docker pull postgres`.

# Mobile Setup
1. In the terminal of your choice, navigate to the umigrate project, then navigate to the umigrate/mobile/src/ directory.
2. Install the required packages by running the command `npm install`.
3. Install the Expo CLI globally by running the command `npm install expo-cli -g`.
4. Sign up for expo [here](https://expo.io/signup).
5. Log into Expo through your terminal by running the command `expo login -u USERNAME_OR_EMAIL -p PASSWORD`
