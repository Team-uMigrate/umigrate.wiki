# Summary
This document will explain how the Django API works and is used in the uMigrate project.

# Opening the API source code
When opening the API source code, ensure you are opening the 'umigrate/api/src' folder instead of the top-level folder of the project. This will prevent any reference issues in your IDE. Also, whenever running any command in your terminal for the API, ensure that your virtual environment is activated. It usually will be activated if you opened the project in VS Code (you will see the word '(env)' to the left of the command line in the terminal). If it is not activated, you can activate it by running the command ```.\env\Scripts\activate``` for Windows command prompt or ```source bin\activate``` in a Linux, Mac, or any Bash terminal.

# Creating the datebase
When working locally, the API will use a SQLite Database, which is a .sqlite3 file located in your project. To create this file, you can run the command ```python manage.py migrate``` in your terminal. You will see the file 'db.sqlite3' created and will be a sibling file to 'manage.py'.

# Running the API
To run the API locally, you can open up the terminal in vscode and type ```python manage.py runserver```. You can also press the 'run' button (with or without debugging) to run the API. In your terminal, you can hold ctrl and click the link http://127.0.0.1:8000 to take you to the web page where the API is running locally. Alternatively, you can access the API by typing 'http://127.0.0.1:8000' or 'localhost:8000' into your browswer.

# Registration
If you do not have a user created yet, you can do so by navigating to the '/auth/registration/'. Fill out the 'Email', 'Password1', and 'Password2' fields, but use your @uwaterloo.ca. You DO NOT need to fill out the 'Username' field. Once the fields have been filled out, press the POST button and you will get a response in the panel saying that the verification e-mail was sent. This email can be found in your terminal, and it will show you a link to confirm your registration. Press ctrl and click the link to open the link in your browser and you will be taken to the '/auth/login/' endpoint while also automatically confirming your registration. Type the email and password you used to register into the 'Email' and 'Password' field. You DO NOT need to fill out the 'Username' field. Once the fields have been filled out, press the POST button and you will be logged in. You can now go to the '/auth/user/' endpoint to fill out your information as well as all other endpoints available on the API. Note that the 'Preffered name' field is the default way of identifying users in the browsable API, so it's recommended that you put a name here too.

