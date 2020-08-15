# Summary
This document will explain how the Django API works and how it is used in the uMigrate project.

# Opening the API source code
When opening the API source code, ensure you are opening the 'umigrate/api/src' folder instead of the top-level folder of the project. This will prevent any reference issues in your IDE/text-editor. Also, whenever running any command in your terminal for the API, ensure that your virtual environment is activated. It usually will be activated if you opened the project in VS Code (you will see the word '(env)' to the left of the command line in the terminal). If it is not activated, you can activate it by running the command ```.\env\Scripts\activate``` for Windows command prompt or ```source bin\activate``` in a Linux, Mac, or any Bash terminal. Follow this link for more information on getting a virtual environment running: https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/26/python-virtual-env/.

Then, use `pip install -r requirements.txt` inside the virtual environment to install the required dependencies for the api.

# Creating the datebase
When working locally, the API will use a SQLite Database, which is a .sqlite3 file located in your project. To create this file, you can run the command ```python manage.py migrate``` in your terminal. You will see the file 'db.sqlite3' created and will be a sibling file to 'manage.py'. You can delete the db.sqlite3 file to erase the database, and can always create the file again by running the command once more.

# Running the API
To run the API locally, you can open up the terminal in vscode and type ```python manage.py runserver```. You can also press the 'run' button (with or without debugging) to run the API. In your terminal, you can hold ctrl and click the link http://127.0.0.1:8000 to take you to the web page where the API is running locally. Alternatively, you can access the API by typing 'http://127.0.0.1:8000' or 'localhost:8000' into your browswer.

# Registration
If you do not have a user created yet, you can do so by navigating to the '/auth/registration/'. Fill out the 'Email', 'Password1', and 'Password2' fields, but use your @uwaterloo.ca. You DO NOT need to fill out the 'Username' field. Once the fields have been filled out, press the POST button and you will get a response in the panel saying that the verification e-mail was sent. This email can be found in your terminal, and it will show you a link to confirm your registration. Press ctrl and click the link to open the link in your browser and you will be taken to the '/auth/login/' endpoint while also automatically confirming your registration. Type the email and password you used to register into the 'Email' and 'Password' field. You DO NOT need to fill out the 'Username' field. Once the fields have been filled out, press the POST button and you will be logged in. You can now go to the '/auth/user/' endpoint to fill out your information as well as all other endpoints available on the API. Note that the 'Preffered name' field is the default way of identifying users in the browsable API, so it's recommended that you put a name here too.

# Django Components
The following is a brief overview of the different components of the Django API. For more information, check out https://www.djangoproject.com/ and https://www.django-rest-framework.org/.

## Models
Models are classes that represent how data is stored in a table in a database. They contain fields that represent columns in a table. Objects can be created from these model classes and the contents of those objects can be stored or retrieved from the database. For more information on models, check out https://docs.djangoproject.com/en/3.0/topics/db/models/.

## Serializers
Serializers are classes that convert query data from the database to JSON data to be served by the API, and vice versa. They are tied to the models and can be used to validate JSON data received by the API, and perform other transformations on the data before converting it to query data. For more information on serializers, check out https://www.django-rest-framework.org/api-guide/serializers/.

## URL Patterns
URL patterns are responsible for mapping endpoints in the url to API views. Variables such as strings an integers can be placed in a url path so that it can be used in the mapped API views. For more information on URL patterns, check out https://docs.djangoproject.com/en/3.0/topics/http/urls/. 

## API Views
API views are a subset of views, which are classes that contain the logic of the API. API views are the endpoints in the API and will receive HTTP requests from the URL patterns and will return and HTTP response. Inbetween receiving the request and returning the response, the API view will use the models to manipulate data in the database, as well as the serializers to convert between query data and JSON data and vice versa. For more information on API views, check out https://www.django-rest-framework.org/api-guide/views/.
